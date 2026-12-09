<!-- markdownlint-disable -->

# Hardening Report: crystal-ameba--github-action/v0.12.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **crystal-ameba--github-action/v0.12.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### hardcoded-credentials (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In action.yml, the env block sets `GITHUB_TOKEN: secrets.GITHUB_TOKEN` as a plain literal string value rather than a GitHub Actions expression (`${{ secrets.GITHUB_TOKEN }}`). This means the literal text "secrets.GITHUB_TOKEN" is assigned to the GITHUB_TOKEN environment variable instead of the actual secret value. While this is likely a misconfiguration rather than a real credential leak, it matches the hardcoded-credentials pattern (a `token` key with an alphanumeric literal value).

Locations:

- `action.yml:8`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index e6b0aa3..38d55b2 100644
--- a/action.yml
+++ b/action.yml
@@ -5,7 +5,7 @@ runs:
   using: 'docker'
   image: 'Dockerfile'
 env:
-  GITHUB_TOKEN: secrets.GITHUB_TOKEN
+  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
 branding:
   icon: 'code'
   color: 'red'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** hardcoded-credentials, prior-fix

**Notes:**

Re-applied the previous harden's change in action.yml: the top-level env value GITHUB_TOKEN was the plain text 'secrets.GITHUB_TOKEN' and is now the expression ${{ secrets.GITHUB_TOKEN }}. That is the same patch as before. No other files needed changes. Note that GitHub ignores a top-level env: block in an action's metadata file, so this edit removes the match on the credential pattern but should not change how the action runs. The token still has to come from the calling workflow.

