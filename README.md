# Job Search Automation

A self-hosted n8n workflow that checks remote job listings, filters relevant opportunities, skips previously notified jobs, and sends new matches directly to Telegram.

![Original job search workflow](assets/workflow.png)

## The problem

Searching multiple job listings manually takes time, and the same opportunities often appear repeatedly. I built this personal automation to make job discovery more manageable and spend more time reviewing relevant listings instead of searching for them.

## How it works

```mermaid
flowchart LR
    A[Hourly schedule] --> B[Himalayas API]
    B --> C[Split listings]
    C --> D[JavaScript filtering]
    D --> E[Check sent jobs table]
    E --> F[Limit alerts]
    F --> G[Send Telegram message]
    G --> H[Record sent job]
```

| Stage | Purpose |
| --- | --- |
| Schedule Trigger | Poll on a recurring schedule. |
| HTTP Request | Fetch remote opportunities from Himalayas. |
| Split Out | Process individual jobs from the API response. |
| Code in JavaScript | Filter by relevant title, freshness, and eligibility metadata; remove duplicates within a batch. |
| If row does not exist | Skip jobs already present in the persistent Data Table. |
| Limit | Cap the number of alerts per execution. |
| Send Job Alert | Deliver job details and the source link through Telegram. |
| record sent job | Store a job ID after successful delivery. |

## Tech stack

n8n · JavaScript · REST API · JSON · n8n Data Tables · Telegram Bot API · Ubuntu · Docker

## Results

My original personal workflow ran on a self-hosted n8n instance and sent relevant job alerts to my phone. In my own use, I reported reducing manual job-search time from approximately 1–2 hours to about 15 minutes a day. This is a personal estimate, not a controlled benchmark or a guarantee for other users.

## Setup

The downloadable [workflow](workflows/job-search.json) is an inactive, credential-free reconstruction of the original eight-node workflow shown above. Its original JSON export was unavailable when packaging this repository, so the public version uses new configurable filtering defaults. The original live workflow has not been modified. This template has local logic tests but has not yet been imported or integration-tested against a live n8n instance.

1. Use an n8n version supporting Data Tables (the original project used self-hosted n8n 2.x).
2. Import `workflows/job-search.json` into a new workflow. Keep it unpublished while configuring it.
3. Create a Data Table named `sent_jobs` in the same n8n project. Add five **String** columns: `jobId`, `title`, `company`, `url`, `sentAt`. A header-only CSV is included in `docs/` for reference.
4. In **If row does not exist** and **record sent job**, select that same table. Set the lookup to `jobId` equals `{{ $json.jobId }}`. In the insert node, map the five columns as specified in the template; use the linked Limit item, not the Telegram response, to recover the original job fields.
5. Create a Telegram bot using [BotFather](https://t.me/BotFather), message your bot, configure the Telegram API credential in n8n, and replace the chat ID placeholder in **Send Job Alert**. Never publish your token or chat ID.
6. Adjust the JavaScript config (keywords, country, UTC offset, maximum age) and the Limit node. The sample defaults target automation/AI roles in the Philippines, UTC+8, updated within seven days, with at most five alerts per run.
7. Execute manually and inspect the output. Temporarily set Limit to 1 while testing. Verify that the received alert links to the right listing and that the matching row is stored. Repeat with the same input and confirm it is skipped.
8. Publish only after the checks pass. The default schedule is hourly; the browse API can cache results for up to two hours, so polling every two hours may be sufficient. Configure the workflow timezone if needed.

## Testing

Run the local tests using Node.js 20+ (no dependencies):

```bash
node --test tests/workflow.test.cjs
```

The tests execute the JavaScript embedded in the actual template, validate the workflow shape and check that credentials are absent. They do not exercise the live API, Telegram or Data Table service. See [manual acceptance checks](docs/testing.md).

## Reliability and limitations

- The stable Himalayas job URL (`guid`) is the deduplication key. Already-sent records persist across executions in the selected Data Table.
- Recording a job only after the alert succeeds avoids marking an unsent message as delivered. This is not exactly-once delivery: a failed insert after successful delivery or overlapping runs can still cause duplicates. Avoid concurrent runs; inspect failures before retrying.
- The template fetches one page of up to 20 listings per run. It does not guarantee coverage of all remote jobs. Older matches can be missed if the feed moves quickly or the alert cap is reached.
- `pubDate` is the provider's last-updated timestamp, not necessarily the original posting date. Expiry and eligibility metadata may be incomplete or stale. Check the original listing for status and requirements before applying.
- Filtering is rules-based; no AI model or paid AI service is required. No applications are submitted automatically.
- Keep tokens and private identifiers in n8n credentials or local configuration. The sample workflow is not a live deployment.

## Data source

Job data is sourced from [Himalayas](https://himalayas.app/). See their [Remote Jobs API documentation](https://himalayas.app/docs/remote-jobs-api) and [n8n Data Table documentation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.datatable/rows/) for configuration details.

## Author

Ian Mendoza — [GitHub](https://github.com/mendoza-i)
