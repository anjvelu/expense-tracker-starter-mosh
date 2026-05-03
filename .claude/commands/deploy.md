Run the full deployment pipeline: tests → production build → staging push.

## Steps

### 1. Run tests
```bash
npm test
```
If the project has no test framework configured, note it and continue. Do not abort for missing test setup — warn the user and proceed.

### 2. Build production bundle
```bash
npm run build
```
Abort and report the error if this step fails. Do not proceed to staging with a broken build.

### 3. Push to staging
```bash
npm run deploy:staging
```
If no `deploy:staging` script exists in `package.json`, check for alternatives (`gh-pages`, `netlify deploy`, `vercel --prod`, etc.). If none found, list the contents of `dist/` and tell the user the build is ready but no staging target is configured — prompt them to specify one.

## Outcome

Report a concise summary: which steps passed, which were skipped, and the final staging URL or next action required.
