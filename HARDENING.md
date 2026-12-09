<!-- markdownlint-disable -->

# Hardening Report: crystal-ameba--github-action/v0.11.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **crystal-ameba--github-action/v0.11.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### hardcoded-credentials (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In action.yml, the env block sets `GITHUB_TOKEN: secrets.GITHUB_TOKEN`. The value `secrets.GITHUB_TOKEN` is a plain literal string, not a GitHub Actions expression (which would be written as `${{ secrets.GITHUB_TOKEN }}`). This means the environment variable GITHUB_TOKEN is set to the literal text "secrets.GITHUB_TOKEN" rather than the actual secret value — and it constitutes a hardcoded credential assignment matching the pattern `token: <alphanumeric-value>`.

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

In action.yml, the top-level env block set GITHUB_TOKEN to the plain text `secrets.GITHUB_TOKEN`, so the variable held those literal words instead of the secret. I changed it to the expression `${{ secrets.GITHUB_TOKEN }}`, which is the same change the previous harden made. Nothing has been run to check it.

