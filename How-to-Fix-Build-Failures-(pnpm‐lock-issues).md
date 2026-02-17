When a GitHub Action (`build-and-deploy`) fails, check the logs and follow these steps:

**Example log:**
`Error: buildx failed with: ERROR: failed to build: failed to solve:
process "/bin/sh -c if [ -f yarn.lock ]; then yarn build; else npm run build; fi"
did not complete successfully: exit code: 1`


### Steps
1. Run locally `pnpm build`. You should see the same error as CI
2. Look for error keywords like "Type error" in the log. This usually indicates a code issue. Fix the specific code
3. Once the code is fixed, run `pnpm build` again locally. A correct `pnpm-lock.yaml` will be generated automatically
4. Commit both your code changes and the new pnpm-lock.yaml


#### Other case: prerender errors:
If you see an error like:
`Error occurred prerendering page "/rules-to-better-meetings"
`
This points to an issue in Rules.Content.
1. Find the rule mentioned in the log.
2. Fix the content.
3. Re-run `pnpm build` locally to confirm.