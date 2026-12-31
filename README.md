# Code Review Agent

Code Review Agent runs inside Rocket.Chat. It checks GitHub pull requests, uses file history and CODEOWNERS to suggest reviewers, and sends review notifications in Rocket.Chat. It also supports preliminary AI reviews.

## Run the app in a test workspace

You need Git, Node.js with npm, and a Rocket.Chat test workspace where you can install private apps. Check the [Apps-Engine quickstart](https://developer.rocket.chat/apidocs/build-your-first-apps-engine-app) for workspace prerequisites. This app declares Apps-Engine API compatibility in [app.json](app.json).

### Install and package

Clone your fork, replacing `YOUR-USERNAME` with your GitHub username.

```sh
git clone https://github.com/YOUR-USERNAME/CodeReviewAgent_GSoC2025.git
cd CodeReviewAgent_GSoC2025
npm install -g @rocket.chat/apps-cli
npm ci
rc-apps package
```

A successful build produces a ZIP file. You can stop here to check compilation without connecting to a workspace.

### Deploy and verify

1. Run `rc-apps deploy` from the repository root. Follow the prompts to authenticate to your test workspace. Run `rc-apps deploy --help` for authentication options.
2. Open **Code Review Agent** in the workspace's installed apps and check that it is enabled.
3. In a Rocket.Chat room, send `/code-review-agent help`. You should see the available commands. This checks command registration independently of GitHub access.

### Connect a test repository

In the app settings, configure the following fields. Use a test repository whose contents you can share with the configured AI provider. Keep credentials out of source files, chat messages and logs.

| Setting | What to enter |
| --- | --- |
| GitHub Organization/Owner Name | The organization or user that owns the repositories. |
| Repositories List | One repository name per line, without the owner prefix. |
| GitHub Personal Access Token | A token scoped to the test repositories. |
| AI Provider Base URL | The provider's OpenAI-compatible API base URL. |
| AI Model | A model identifier supported by that endpoint. |
| AI Provider API Key | The key for that provider. |

Leave **Enable development mode** off unless you are specifically testing elevated actions in an isolated workspace. It lets users with fewer privileges perform administrative actions.

Save the settings. To link your individual GitHub account, run `/code-review-agent auth` and select **Authorize** in the direct message. This user authorization is separate from the repository token configured by the workspace administrator.

## How the app works

[CodeReviewAgentApp.ts](CodeReviewAgentApp.ts) registers the slash command, settings and scheduled jobs. The PR fetcher runs every 12 hours and calls `runPRProcessingPipeline`. A separate daily job handles reminders.

| Where to look | Responsibility |
| --- | --- |
| [Settings](src/config/settings.ts) | Defines the fields, labels and default values shown to administrators. |
| [Commands](src/commands/CodeReviewAgentCommand.ts) | Routes slash commands such as `help`, `auth` and `status` to their handlers. |
| [Services](src/services/) | Fetches GitHub data, analyzes changes, matches reviewers and sends notifications. |
| [Persistence](src/persistence/) | Stores pull request records and GitHub-to-Rocket.Chat user mappings. |
| [Handlers](src/handlers/) | Responds to settings changes, form submissions and button clicks. |

## Possible follow-up work

- Add tests for reviewer selection when CODEOWNERS and commit history suggest different people.
- Extend the [incoming webhook](src/endpoints/incoming.ts) to verify signatures and process pull request events. The current handler acknowledges requests without processing the payload.
