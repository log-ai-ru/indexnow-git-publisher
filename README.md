# IndexNow Git Publisher
[English](README.md) | [Русский](README.ru.md)

Automated GitHub Actions workflow for detecting meaningful HTML page changes in a website repository, verifying that updated pages are publicly available, and submitting confirmed URLs to the IndexNow API.

The workflow is designed for static websites and Git-based publishing workflows. It stores processing state in the automation repository and supports diagnostic mode before live submissions are enabled.

## Features

- Detects added, modified, and deleted HTML pages.
- Compares meaningful page content rather than relying only on Git file timestamps or commit activity.
- Checks the main page content, title, meta description, canonical URL, and robots directives.
- Ignores configurable URL path patterns.
- Verifies that changed pages are publicly available before submission.
- Checks deleted pages and same-origin redirects.
- Maintains a persistent queue of URLs awaiting confirmation and submission.
- Processes up to 200 confirmed URLs per batch.
- Retries temporary network errors and IndexNow rate-limit or server errors.
- Supports dry-run mode.
- Runs automatically on a schedule or manually through GitHub Actions.

## How It Works

1. The workflow checks out the automation repository and the target website repository.
2. It reads the last successfully processed Git commit SHA.
3. It compares website HTML files between the previous processed revision and the current revision.
4. It identifies meaningful page changes and updates the pending URL queue.
5. It checks the publicly accessible website to confirm that changed pages match the expected published content.
6. It verifies deleted URLs and same-origin redirects before including them in a submission batch.
7. In live mode, it validates the IndexNow API key and submits confirmed URLs.
8. After a successful submission, it removes the submitted URLs from the queue.
9. When the queue is empty, it advances the saved Git revision.
10. It commits updated processing state to the automation repository.

The workflow does not submit every changed file. It focuses on meaningful HTML page changes and verifies the published result before sending URLs.

## Requirements

You need:

- A GitHub account.
- An automation repository containing this workflow.
- A website repository containing the published HTML files.
- A publicly accessible HTTPS website.
- An IndexNow API key and its publicly accessible verification file.
- A GitHub Personal Access Token with read access to the website repository.

The website repository can be private or public.

## Installation

### 1. Add the workflow file

In your automation repository, create this directory structure:

`.github/workflows/`

Create a workflow file inside it:

`indexnow.yml`

Copy the complete workflow from `.github/workflows/indexnow.yml` in this project into that file and commit the changes to your repository's default branch.

Do not rename the required configuration variables or secrets unless you also update the workflow.

### 2. Create a GitHub Personal Access Token

The workflow needs permission to read the website repository.

A fine-grained Personal Access Token is recommended because it allows access to only the required repository and permissions.

1. Open your GitHub account settings.
2. Go to **Developer settings**.
3. Open **Personal access tokens**.
4. Select **Fine-grained tokens**.
5. Click **Generate new token**.
6. Enter a descriptive token name, for example `IndexNow Website Read`.
7. Set an expiration date appropriate for your security policy.
8. Under **Resource owner**, select the account or organization that owns the website repository.
9. Under **Repository access**, select **Only select repositories**.
10. Select the website repository that the workflow must read.
11. Under **Repository permissions**, set:
    - **Contents: Read-only**
12. Leave other repository permissions disabled unless your organization specifically requires them.
13. Generate the token.
14. Copy the token and store it securely.

**Important:** The token is shown only when it is generated. Copy it before leaving the page.

If the website repository belongs to an organization, the organization may require approval for the token. Organization SSO or token policies may also apply.

The token does not need write access to the website repository. It only needs to read its Git history and files.

### 3. Add the GitHub Secret for the website token

Open your automation repository:

**Settings → Secrets and variables → Actions → Secrets**

1. Select **New repository secret**.
2. Enter this exact name:

   `WEBSITE_REPO_TOKEN`

3. Paste the fine-grained Personal Access Token into the value field.
4. Save the secret.

This secret allows the workflow to check out the website repository.

### 4. Add the IndexNow API key

Create an IndexNow API key.

The key must contain 8–128 characters and use only letters, numbers, and hyphens.

For example, a key may look like:

`a1b2c3d4e5f6-example-key`

Use your own unique key, not the example above.

Add the key to your automation repository as a secret:

**Settings → Secrets and variables → Actions → Secrets → New repository secret**

Name:

`INDEX_NOW_API_KEY`

Value:

Your actual IndexNow API key.

Save the secret.

### 5. Publish the IndexNow key verification file

The IndexNow API key must also be publicly accessible on your website.

Create a plain text file named `<YOUR_API_KEY>.txt`, replacing `<YOUR_API_KEY>` with your actual API key. Do not use `YOUR_API_KEY.txt` as the literal filename.

The file must be available at the website root:

`https://example.com/YOUR_API_KEY.txt`

The file contents must consist of the exact same API key.

For example, if your key is:

`a1b2c3d4e5f6-example-key`

Then the public file must be:

`https://example.com/a1b2c3d4e5f6-example-key.txt`

And its contents must be exactly:

`a1b2c3d4e5f6-example-key`

Do not add HTML, JSON, quotation marks, or other text.

Make sure the file is publicly accessible over HTTPS before enabling live submissions.

### 6. Configure GitHub Actions Variables

Open your automation repository:

**Settings → Secrets and variables → Actions → Variables**

Select **New repository variable** and create the following variables.

#### Required variables

| Name | Value | Description |
|---|---|---|
| `WEBSITE_URL` | `https://example.com` | Website origin. Use HTTPS, without a trailing slash or additional path. |
| `WEBSITE_REPOSITORY` | `owner/repository` | GitHub owner and repository name of the website. |

Examples:

`WEBSITE_URL`:

`https://example.com`

`WEBSITE_REPOSITORY`:

`my-company/my-website`

Use your actual website address and repository name.

#### Optional variables

| Name | Example value | Description |
|---|---|---|
| `WEBSITE_BRANCH` | `main` | Website branch to monitor. Defaults to `main`. |
| `INDEXNOW_DRY_RUN` | `true` | Diagnostic mode. Defaults to `true`. |
| `INDEXNOW_EXCLUDED_PATHS` | `/authors/,/tags/,/page/` | Comma-separated URL path fragments to exclude. |

If optional variables are not created, the workflow uses its built-in defaults.

**Important:** The variable names must match exactly. Variables and secrets are different GitHub settings and must be added in their respective sections.

### 7. Configure workflow permissions

The workflow uses GitHub's automatically provided `GITHUB_TOKEN` to save its processing state in the automation repository.

The workflow requests:

`permissions: contents: write`

Make sure repository settings allow this permission:

1. Open the automation repository.
2. Go to **Settings → Actions → General**.
3. Find **Workflow permissions**.
4. Select **Read and write permissions**.
5. Save the settings.

This permission applies to the automation repository. It does not grant write access to the website repository.

The separate `WEBSITE_REPO_TOKEN` remains read-only.

## Configuration Reference

### Secrets

| Secret | Required | Purpose |
|---|---|---|
| `WEBSITE_REPO_TOKEN` | Yes | Fine-grained token used to read the website repository. |
| `INDEX_NOW_API_KEY` | Required for live submissions | IndexNow API key used to validate and submit URLs. |

### Variables

| Variable | Required | Default |
|---|---|---|
| `WEBSITE_URL` | Yes | None |
| `WEBSITE_REPOSITORY` | Yes | None |
| `WEBSITE_BRANCH` | No | `main` |
| `INDEXNOW_DRY_RUN` | No | `true` |
| `INDEXNOW_EXCLUDED_PATHS` | No | `/authors/,/tags/,/page/` |

### Excluded paths

`INDEXNOW_EXCLUDED_PATHS` accepts comma-separated path fragments.

Example:

`/authors/,/tags/,/page/,/search/`

A URL containing one of these fragments will be excluded from processing.

The default exclusions are:

- `/authors/`
- `/tags/`
- `/page/`

Set a custom value only if you need different exclusions.

## First Run and Baseline Initialization

On its first successful run, the workflow initializes its baseline Git revision.

It records the current website commit SHA in:

`state/last-processed-sha`

No URLs are submitted during this initialization.

This is intentional. The workflow starts monitoring changes from the current revision instead of submitting every existing page on the website.

Subsequent runs compare new website commits against the saved revision.

## Dry-Run Mode

Dry-run mode is enabled by default.

Set:

`INDEXNOW_DRY_RUN=true`

In this mode, the workflow:

- Detects meaningful HTML changes.
- Updates the pending queue.
- Checks whether changed pages are publicly available.
- Displays the confirmed URLs in the Actions log.
- Does not send requests to the IndexNow API.
- Does not remove URLs from the queue as successfully submitted.

Use dry-run mode to verify the configuration and inspect the workflow logs before enabling real submissions.

**Important:** The queue can accumulate URLs while dry-run mode is enabled. This is expected.

## Enabling Live Submissions

Only enable live submissions after all configuration steps are complete.

Before switching to live mode, confirm that:

- `WEBSITE_URL` points to the correct HTTPS website origin.
- `WEBSITE_REPOSITORY` identifies the correct website repository.
- `WEBSITE_BRANCH` points to the branch used for publishing.
- `WEBSITE_REPO_TOKEN` can read the website repository.
- `INDEX_NOW_API_KEY` contains the correct API key.
- The public key verification file is available at the correct URL.
- Dry-run logs show the expected confirmed URLs.
- The automation repository has the required write permissions.

Then change the variable:

`INDEXNOW_DRY_RUN=false`

The workflow will be allowed to submit confirmed URLs to IndexNow.

Do not put API keys or Personal Access Tokens in the workflow YAML, repository files, or public README.

## Running the Workflow

The workflow supports two triggers.

### Automatic schedule

The workflow is scheduled with:

`44 * * * *`

It is configured to run hourly at minute 44 UTC.

GitHub Actions scheduling is not guaranteed to start at the exact minute. GitHub may delay scheduled runs during periods of high load.

Scheduled workflows run from the repository's default branch.

### Manual execution

To start a run manually:

1. Open the automation repository.
2. Select **Actions**.
3. Open **IndexNow Git Publisher**.
4. Click **Run workflow**.
5. Select the branch containing the workflow.
6. Confirm by clicking **Run workflow**.

Open the resulting run to inspect its logs and status.

## Processing State

The workflow stores its state in the automation repository:

| File | Purpose |
|---|---|
| `state/last-processed-sha` | Last fully processed website Git revision. |
| `state/pending.json` | Queue of URLs awaiting verification or submission. |
| `state/queue-target-sha` | Website revision associated with the current pending queue. |
| `state/current-batch.json` | Temporary file containing the current verified batch. It is removed during state saving. |

The workflow commits changes to the `state/` directory automatically.

Do not manually edit or delete these files unless you understand the consequences for the processing queue and saved Git revision.

## Important Notes

- The workflow monitors HTML files in the website repository.
- Meaningful changes are determined using the main content, title, description, canonical URL, and robots directives.
- The workflow verifies published content before submitting changed URLs.
- Deleted URLs are checked separately.
- Cross-origin redirects are not accepted as confirmation.
- Up to 200 confirmed URLs are processed in one batch.
- Temporary errors may leave URLs in the queue for a later run.
- GitHub Actions may delay scheduled executions.
- The workflow requires the website repository's Git history. Keep the relevant commit history available.
- If the website repository history is rewritten or a saved commit becomes unavailable, manual recovery of the saved processing state may be necessary.
- IndexNow submission is a notification to participating search engines. It does not guarantee crawling, indexing, ranking, or immediate search result updates.

## Troubleshooting

### Website repository checkout fails

Check:

- `WEBSITE_REPOSITORY` is in `owner/repository` format.
- `WEBSITE_REPO_TOKEN` exists and has not expired.
- The token has access to the selected website repository.
- The token has `Contents: Read-only`.
- Organization approval or SSO authorization is complete, if required.

### Website URL validation fails

Check that `WEBSITE_URL`:

- Starts with `https://`.
- Contains only the website origin.
- Has no trailing slash.
- Does not contain a path, query string, or fragment.

Correct format:

`https://example.com`

Incorrect formats:

`http://example.com`

`https://example.com/`

`https://example.com/blog/`

### IndexNow key validation fails

Check:

- `INDEX_NOW_API_KEY` contains the correct key.
- The public key file exists at `https://example.com/YOUR_API_KEY.txt`.
- The file is accessible without authentication.
- Its contents exactly match the secret.
- The file is served over HTTPS.

### Workflow cannot save processing state

Check:

**Settings → Actions → General → Workflow permissions**

The automation repository must allow read and write permissions for `GITHUB_TOKEN`.

Also check that the workflow has:

`permissions: contents: write`

### No URLs are submitted

Check:

- Whether the first run only initialized the baseline.
- Whether any meaningful HTML changes were detected.
- Whether changed pages passed public verification.
- Whether the pending queue contains URLs.
- Whether `INDEXNOW_DRY_RUN` is still `true`.

## License

This project is distributed under the MIT License. See the `LICENSE` file.

## Author

Developed and maintained by **[LOG-AI](https://log-ai.ru/)** — business process automation, systems integration, and applied AI solutions.
