# Skill: WordPress FTP Multi-site Deploy

Deploy a WordPress theme to multiple sites via FTP using Python + GitHub Actions.

## When to use
- You have a shared theme across multiple WP sites (subdomains or separate domains)
- You want automated deploys on git push without SSH access
- Sites are on shared hosting (Hostinger, SiteGround, etc.) that provides FTP only

## Pattern

### deploy.py structure

```python
import ftplib, os, sys, getpass, time
from pathlib import Path

FTP_HOST = "YOUR_FTP_IP"
FTP_PORT = 21

LOCAL_THEME   = str(Path(__file__).parent / "themes" / "your-theme")
LOCAL_MU_PLUGIN = str(Path(__file__).parent / "mu-plugins" / "activate-theme.php")

SITES = {
    "qa": {
        "label":      "qa.example.com",
        "user":       "ftpuser.qa.example.com",   # subdomain FTP users
        "theme_dir":  LOCAL_THEME,
        "remote_dir": "wp-content/themes/your-theme",
    },
    "production": {
        "label":      "example.com",
        "user":       "ftpuser",                   # main account FTP user
        "theme_dir":  LOCAL_THEME,
        "remote_dir": "wp-content/themes/your-theme",
    },
}

EXCLUDE_DIRS  = {".git", "__pycache__", "node_modules", ".DS_Store"}
EXCLUDE_FILES = {".DS_Store", ".gitignore", ".gitkeep"}

def ensure_remote_dir(ftp, path):
    parts = path.strip("/").split("/")
    current = ""
    for part in parts:
        current = current + "/" + part if current else part
        try:
            ftp.mkd(current)
        except ftplib.error_perm as e:
            if "550" not in str(e):
                raise

def upload_dir(ftp, local_dir, remote_dir):
    total, failed = 0, []
    for root, dirs, files in os.walk(local_dir):
        dirs[:] = [d for d in dirs if d not in EXCLUDE_DIRS]
        rel_root = os.path.relpath(root, local_dir)
        remote_root = remote_dir if rel_root == "." else remote_dir + "/" + rel_root.replace(os.sep, "/")
        ensure_remote_dir(ftp, remote_root)
        for filename in files:
            if filename in EXCLUDE_FILES:
                continue
            local_path  = os.path.join(root, filename)
            remote_path = remote_root + "/" + filename
            try:
                with open(local_path, "rb") as f:
                    ftp.storbinary(f"STOR {remote_path}", f)
                total += 1
            except Exception as e:
                failed.append((remote_path, str(e)))
    return total, failed

def deploy_site(key, cfg, password):
    ftp = ftplib.FTP()
    ftp.connect(FTP_HOST, FTP_PORT, timeout=30)
    ftp.login(cfg["user"], password)
    ftp.set_pasv(True)
    try:
        ftp.cwd("public_html")
    except ftplib.error_perm:
        pass  # already at web root

    # Upload mu-plugin first
    ensure_remote_dir(ftp, "wp-content/mu-plugins")
    with open(LOCAL_MU_PLUGIN, "rb") as f:
        ftp.storbinary("STOR wp-content/mu-plugins/activate-theme.php", f)

    total, failed = upload_dir(ftp, cfg["theme_dir"], cfg["remote_dir"])
    ftp.quit()
    return len(failed) == 0
```

### GitHub Actions workflow — QA

```yaml
# .github/workflows/deploy-qa.yml
name: Deploy → QA
on:
  push:
    branches: [release/qa]
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: qa
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r requirements.txt
      - name: Deploy
        env:
          FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }}
        run: python deploy.py qa
```

### GitHub Actions workflow — Production

```yaml
# .github/workflows/deploy-production.yml
name: Deploy → Production
on:
  push:
    branches: [release/production]
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r requirements.txt
      - name: Deploy site-1
        env: { FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }} }
        run: python deploy.py site1
      - name: Deploy site-2
        env: { FTP_PASSWORD: ${{ secrets.FTP_PASSWORD }} }
        run: python deploy.py site2
```

## Branch strategy

| Branch | Deploys to |
|--------|-----------|
| `release/qa` | QA only |
| `release/production` | All production sites (NOT qa) |

Keep QA separate so production deploys never accidentally overwrite QA state.

## Pitfalls

- **FTP timeout**: GitHub Actions runners sometimes can't reach Hostinger FTP. Retry by pushing an empty commit to the branch.
- **Wrong public_html path**: If the main account FTP user drops you into home dir, `cwd("public_html")` must succeed. For subdomain users, FTP root IS the subdomain docroot — `cwd("public_html")` will fail and should be silently ignored.
- **`storbinary` silent success**: FTP returns 226 even if the file lands in the wrong place. Always verify with a version curl check after deploy.
- **Sync QA branch**: Remember to `git merge release/production` into `release/qa` after production changes, or QA drifts.
