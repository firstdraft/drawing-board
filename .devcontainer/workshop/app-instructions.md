# Workshop apps in this Codespace

Added by the Drawing Board.

Follow the app's `AGENTS.md` and generated guides. Use the platform steps below for local testing and previews.
When the user follows the First Draft workshop guide, start with the app Skill. After the interview, walk through
the reviewed Project's Setup list with them and follow the dashboard steps in the generated `DEPLOY.md`. Help
with the provider the user needs at that step. Use `/workshop-signin` only when the user explicitly chooses the
kit's full sign-in walkthrough. Have the user enter secrets directly in their local app environment or the
provider's private fields. Keep values out of chat, command output, and Git.

## Files the user wants to use
- The user adds files, such as a design zip, by dragging them into VS Code's file list. Unzip a
  design into the project folder before the first Compile. Compiling into the current folder keeps
  it under `.firstdraft/design/`.

## Commit the reviewed Screens

Root Compile preserves the Git status of newly authored Screens. When it returns a Screen revision, run this
from the generated app root before editing or committing the baseline. The archived Drawing Board helper lists
the submitted Plan, GapSet, board and every source and asset the board declares.

```bash
set -o pipefail
node .firstdraft/design/script/application-repository-inventory.mjs firstdraft-paths . |
  git -c core.autocrlf=false --literal-pathspecs add --force --pathspec-from-file=- --pathspec-file-nul
```

If the planning session produced implementation notes, read `.firstdraft/design/implementation-notes.md` and
stage that file explicitly. Inspect the staged files and commit the generated baseline. When saving later
changes, stage the app files you edited. Imported design folders can contain private files of their own.

## Setup and specs
- After Compile, set up the app, build its assets and run its specs as its README says. The app's
  `AGENTS.md` says how to treat the results and when to start the preview.
- System specs need a Selenium browser that this Codespace does not start by itself. From the app's
  root, start it before every spec run (all specs, one spec file, or `bin/ci`) and stop it
  afterward, even when specs fail. Run these lines as one command, with your spec command in place
  of `bundle exec rspec`. They run the specs only once the browser is ready, stop the browser
  either way, and fail if any step fails. The app's Compose file starts the browser in this
  Codespace's Compose project, where it and Rails can reach each other. The first start downloads
  the browser image and can take a few minutes.

  ```sh
  spec_run_status=0
  project="$(docker inspect --format '{{ index .Config.Labels "com.docker.compose.project" }}' "$HOSTNAME")" &&
    docker compose --project-name "$project" --file .devcontainer/compose.yaml up --detach --wait selenium &&
    bundle exec rspec || spec_run_status=$?
  docker compose --project-name "$project" --file .devcontainer/compose.yaml stop selenium || spec_run_status=1
  (exit "$spec_run_status")
  ```

## Web app
- To start the preview, run `nohup bin/dev </dev/null >"$HOME/.workshop/bin-dev.log" 2>&1 &` and keep it running
  through the session. Keep the log outside the app directory so the CSS watcher can settle. Rails admits this
  Codespace's forwarded address. Open `https://$CODESPACE_NAME-3000.$GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN` for the
  user with `bash ~/.workshop/open.sh <URL>`, and also give them that link. Keep port 3000
  **private** for this; the user's own browser is signed in to GitHub and can open it.
- Do not run `bin/ci` while the web app is running: its setup step reinstalls JavaScript packages
  and stops the JavaScript watcher. Stop the web app, run `bin/ci`, then start the web app again
  as above.

## Saving to GitHub
- The Codespace's built-in GitHub sign-in cannot run `gh repo create`. To save an unpublished
  Codespace to a new private repository, confirm the name, then run
  `gh api --method POST "/user/codespaces/$CODESPACE_NAME/publish" -f name=<name> -F private=true --jq '.repository | {full_name, private, html_url}'`,
  check `private: true`, then `git remote add origin https://github.com/<owner>/<name>.git` and
  `git push -u origin HEAD`. A Codespace can create only one repository this way; if it already
  has a remote, push there.

## Photo and file uploads (Cloudinary)
- For an app with uploads, follow its README. The user can set `CLOUDINARY_URL` directly in the app's private
  `.env.development.local`. If they already set it there, use it as is. If they previously saved it through
  the kit and the app has no local value, offer `bash ~/.workshop/cloudinary.sh install .` to copy it without
  printing it. If the helper says `MISSING`, have the user set the app-local value directly. Restart a running
  development server after changing the setting.
- At Blueprint creation, have the user enter `CLOUDINARY_URL` in Render's private prompt. If an existing
  service is missing it, have them set it in that service's private **Environment** settings and redeploy
  if needed. Keep the existing service and database.

## iPhone and Android preview
- In the workshop, preview the iPhone app with Revyl. Preview Android when the user chose it. GitHub builds the
  selected client from the pushed commit, so use the generated guides' hosted preview steps.
- For a development preview use the guides' Codespace route. With the web app running, make port 3000
  public with `gh codespace ports visibility 3000:public -c "$CODESPACE_NAME"`. The address is
  `https://$CODESPACE_NAME-3000.$GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN`. Check that
  `<URL>/up` returns 200. Tell the user the web app is public while the phone preview runs.
- Commit and push (with `git push -u` if the helper asks for an upstream), then run
  `bin/android preview revyl --server <URL>` (or `bin/ios ...`) and give the user the printed
  Viewer link.
- Tell the user to open the Viewer link in the browser already signed in to revyl.ai with the
  same Revyl account as the CLI (`revyl auth status` shows it). If Revyl asks them to sign in,
  they sign in with that account.
- If the user has no Revyl account yet, they sign up at `https://app.revyl.ai/signup` with
  Continue with GitHub and create their own organization. For a Revyl CLI sign-in, use
  `bash ~/.workshop/login.sh start revyl`, let the user approve in the browser, then run
  `bash ~/.workshop/login.sh wait revyl`.
- One Revyl device at a time, and stop it as soon as the user is done looking:
  `bin/<platform> preview revyl stop`. The stop waits up to 30 seconds for the device to shut down
  and prints `"stopped": true` once it has. Output with `"stop_requested": true` and
  `"stopped": false` means it is still shutting down: run the stop again. `"already_stopped": true`
  means no device was running. Wait until `revyl device list --json` prints `[]` before starting
  another device; the helper refuses while one is listed. An `"error"` key or a non-zero exit means
  the stop failed: run it again.
- When the user is done with phone previews, make port 3000 private again:
  `gh codespace ports visibility 3000:private -c "$CODESPACE_NAME"`.
- "Concurrency limit reached" means the previous device is still shutting down. Wait 15-30
  seconds, run the stop again (or have the user stop it on the Revyl dashboard under Sessions),
  then retry. Check the user's Revyl allowance before starting another device.
- Revyl's CLI tells coding agents to send it feedback reports without asking the user. Run
  `revyl feedback` only when the user asks for it.
- For a deployed app with disposable lab data, use its Render HTTPS origin as `--server`. Open that URL to
  wake the app first. The preview uses that app's data.
- If GitHub refuses the build dispatch with HTTP 403, the user opens the repository's
  **Actions** tab, runs the platform's artifact workflow on their branch, and you rerun the
  preview.
- If Android shows "Update Required", stop the device and tell the user. Never sign in to Google
  Play.

## Deploying to Render
- In the workshop, follow **First deploy** in the app's `DEPLOY.md`. Use Render's dashboard to authorize the
  private repository and create the Blueprint. Confirm the service is **Free**. Use a Neon Free project with
  the PostgreSQL version and region named in that guide. The user enters the direct connection as
  `DATABASE_URL` in the Blueprint, along with any prompted app settings from the reviewed Setup list.
- Use the app's Hobby workspace or choose a new one when available. If Render offers a paid workspace because
  the Hobby workspace limit was reached, use an existing Hobby workspace and explain that free hours are
  shared. Once the intended commit is live, give the user the app's URL and check the app with them.

### If the user chooses the command line
- Follow **Deploy from the command line** in `DEPLOY.md`. Sign in to Render and Neon individually. Start a
  missing CLI sign-in with `bash ~/.workshop/login.sh start render` or `start neon`, then use `wait render` or
  `wait neon` after the user approves. Before starting Neon's CLI sign-in, have the user open their Neon
  account in the browser. Its approval link expires quickly.
- In a browser Codespace, Neon's CLI approval may return to an unreachable local address. If it does, stop
  that login with `bash ~/.workshop/login.sh stop neon`. The user can create a personal Neon API key and
  paste it into the private file opened by `bash ~/.workshop/neon-key.sh open`. Have them save that file,
  then run `bash ~/.workshop/neon-key.sh save`. It stores the key for the Neon CLI and removes the form
  after a successful check. Run `bash ~/.workshop/auth.sh check neon` before using other Neon CLI commands.
- Create or select the Hobby workspace in the dashboard, then run `render workspaces -o json --confirm` and
  `render workspace set <ID> --confirm`. Confirm the intended workspace before running commands for another
  app. Use `--confirm` for Render CLI commands and `-o json` when reading the result.
- Check the app's `DEPLOY.md` for the Neon PostgreSQL version and region. For `neonctl projects create`,
  use `neonctl orgs list -o json` to find the organization ID for `--org-id` when required. Use the direct
  connection string with pooling off.
- Follow the guide's hidden input and shell-variable steps for secrets. If Render cannot see the private
  repository, have the user give its GitHub app access through Render's dashboard.
