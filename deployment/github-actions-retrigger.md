# Skill: Retrigger Failed GitHub Actions Run

When a GitHub Actions deploy fails (e.g. FTP timeout), retrigger it without making a real code change.

## Option 1 — Empty commit (no API token needed)

```bash
git checkout release/qa        # or whichever branch the workflow watches
git commit --allow-empty -m "retrigger deploy — rerun after FTP timeout"
git push origin release/qa
git checkout -        # switch back to previous branch
```

## Option 2 — GitHub API rerun (requires token with repo Actions write scope)

```bash
# Get run ID
curl -s "https://api.github.com/repos/ORG/REPO/actions/runs?per_page=5" \
  | python3 -c "
import json,sys
for r in json.load(sys.stdin)['workflow_runs']:
    print(r['id'], r['status'], r['conclusion'], r['head_sha'][:7], r['display_title'][:50])
"

# Rerun only failed jobs
curl -X POST \
  "https://api.github.com/repos/ORG/REPO/actions/runs/RUN_ID/rerun-failed-jobs" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json"
```

## Check run status and step outcomes

```bash
curl -s "https://api.github.com/repos/ORG/REPO/actions/runs/RUN_ID/jobs" \
  | python3 -c "
import json,sys
for job in json.load(sys.stdin)['jobs']:
    print('JOB:', job['name'], '|', job['conclusion'])
    for step in job['steps']:
        print('  STEP:', step['name'], '|', step['conclusion'] or step['status'])
"
```

## When to use which option

| Situation | Use |
|-----------|-----|
| No GitHub token available | Empty commit |
| Want to rerun without polluting git history | API rerun |
| Workflow watches a branch you can push to | Empty commit |
| Workflow is on a protected branch | API rerun |
