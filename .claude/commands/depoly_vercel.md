Deploy this project to Vercel and share the live URL when done.

Follow these steps exactly:

1. **Check Vercel CLI** — run `vercel --version`. If it fails, install it globally: `npm install -g vercel`

2. **Build the project** — run `npm run build` and confirm the `build/` output directory was created successfully. Fix any build errors before proceeding.

3. **Deploy to Vercel** — run the following command to deploy without interactive prompts:
   ```
   vercel --yes --build-env NODE_ENV=production
   ```
   If this is the first deploy, Vercel will scaffold a project. Use these answers for any prompts:
   - Link to existing project? → No
   - Project name → accept default
   - Root directory → `.` (current directory)
   - Override build settings? → Yes
     - Build command: `npm run build`
     - Output directory: `build`
     - Install command: `npm install`

4. **Promote to production** — once the preview deploy succeeds, run:
   ```
   vercel --prod --yes
   ```

5. **Report the URL** — extract the production URL from the output and present it clearly to the user as the live link.

If at any step you encounter an authentication error (`vercel login` required), tell the user to run `! vercel login` in the prompt so they can authenticate interactively, then re-run this command.
