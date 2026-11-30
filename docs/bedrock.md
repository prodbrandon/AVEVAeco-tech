# Bedrock, and the $350

The language model is already in the product. `app.py` calls `gpt-3.5-turbo` twice inside every `process_data` event: once to invent mineral weights, once to write a mining paragraph of at most 200 words. Both results are printed on the server. The paragraph is also emitted on `console_output`. The weights are passed through `eval`.

Moving that to Amazon Bedrock is a provider swap plus a cost fence. It is not a new platform. Prices below are on-demand text rates reported for US East in November 2026. Confirm them on the Bedrock pricing page before relying on a dollar figure. Rates move, and a regional endpoint for Claude is about 10% more than the global endpoint.

## What the credit should not buy

Bedrock on-demand has no idle charge. The credit disappears when something is left running. With a balance this size, skip all of the following until a measurement says the app needs it:

| Service | Why it does not belong yet |
| --- | --- |
| SageMaker real-time endpoint | The model, if one is promoted, is a small forest or a small GRU over 781 rows. Load the file in the process that already runs. An idle endpoint spends money every hour. |
| Bedrock Provisioned Throughput | A commitment. On-demand is the right mode at this call volume. |
| Knowledge Bases, OpenSearch Serverless | The corpus is one CSV. OpenSearch Serverless has a standing capacity charge that can consume a few hundred dollars in a month by itself. |
| Fine-tuning or a custom model | There is no labeled text set. Custom models add a hosting cost. |
| A second VPC, NAT gateway, or a new ECS cluster | NAT is on the order of a few tens of dollars a month before data charges. The existing Flask process can call `bedrock-runtime` with the same boto3 client it uses for S3. |
| Multi-agent orchestration | Two prompts, one of which should become a cached JSON blob. |

If the credit expires on December 31, 2026, there is one month from the day these notes were written (November 30, 2026). If it lasts through 2027, the same rule applies: fixed monthly cost is the risk, not tokens. The plan does not depend on which expiry is real.

## What to use

| Job | Model | Why |
| --- | --- | --- |
| Suggest a weight JSON for the known columns | Amazon Nova Micro | Cheapest text model in the November 2026 list that can return a short JSON object. About $0.035 per million input tokens and $0.14 per million output tokens, geo / in-region. |
| The short sustainability paragraph, if Nova's writing is too thin | Claude Haiku 5.5 on the global endpoint | About $0.10 per million input and $0.50 per million output. Cap `maxTokens` at 400. |
| A rare, on-demand deeper writeup kicked off by a button | Claude Sonnet 5.5 | About $2 / $10 per million. Not the default. A hundred thousand of the current calls on Sonnet is several times the whole credit. |

Nova Lite ($0.06 / $0.24) is the step up if Micro will not follow the JSON shape. Try Micro first.

Claude charges on this account show up under the model provider in Cost Explorer, not only under the Bedrock service filter. A budget that watches only "Amazon Bedrock" can miss the Claude line. Set the budget on the account, or include the marketplace billing entity.

Call the API with `boto3.client("bedrock-runtime").converse(...)`. One code path, model id from the environment:

```text
BEDROCK_MODEL_ID=amazon.nova-micro-v1:0
BEDROCK_REGION=us-east-1
BEDROCK_MAX_OUTPUT_TOKENS=400
BEDROCK_DAILY_TOKEN_BUDGET=2000000
```

The exact model id string has to match what the account's region lists after model access is enabled. Treat the values above as the intended choice, and check the id in the Bedrock console when the credentials are available. Do not hardcode a second client the way `OpenAI(...)` is hardcoded now.

IAM, when this runs on AWS: a role on the existing task or instance with `bedrock:InvokeModel` limited to those model ARNs. Long-lived access keys in `.env` are how S3 works today. Do not add a second key pair for Bedrock if the process already has a role. Do not bake either into the image.

## Cost of the current call shape

Rough size of today's two prompts, per Analysis click: about 1,400 input tokens and 550 output tokens. That is an estimate for planning, not a measured bill.

| Model | About this much per click | 100,000 clicks |
| --- | --- | --- |
| Nova Micro | $0.00013 | about $13 |
| Haiku 5.5 global | $0.00042 | about $42 |
| Sonnet 5.5 global | $0.0083 | about $830 |

A demo and a semester of iteration sit in the tens of dollars on Micro or Haiku. The weight call should not happen per click at all. The column set is fixed. Cache the parsed JSON in memory, keyed by the sorted column names, and refresh it with an explicit action. After that, a click is one short paragraph.

A local provider belongs next to the Bedrock one: if `BEDROCK_MODEL_ID` is unset, return the equal-weight map and a fixed sentence that says the language model is off. Analysis then runs on a laptop with no account.

## Fences

Put these in before the first paid call.

1. Parse JSON. Never `eval` the body. Validate keys against the dataframe columns and values as floats in range.
2. Daily token counter in the process. When `BEDROCK_DAILY_TOKEN_BUDGET` is exhausted, skip the call and emit the fallback text. A reconnect loop cannot drain the account.
3. AWS Budgets alarm on the account at $25, $75, $150, and $250, email to the address on the credit. This is a console setting, not an application feature.
4. Log input tokens, output tokens, model id, and latency on each call. That is the only way to see whether the estimate above matched reality.
5. Temperature low on the JSON call (0, or the model's minimum). The paragraph can stay near 0.3.

Prompt caching is optional later. At a few hundred tokens of stable system text, the cache write costs more than it saves. Revisit if the system prompt grows to include a large schema or example block.

Guardrails are a per-request add-on. Add them after the JSON call is reliable, to enforce the "JSON only" and length constraints. They are not the first week's work.

## Where the model shows up in the UI

Today the paragraph lands in the Analysis console, prefixed `Sustainability Analysis for {column}`. Keep that event. Add a single text block under the chart when the console is too easy to miss. The dashboard should display the same payload the Analysis page requested, not fire a second `pH` run.

The model is allowed to:

- propose weights, which a human checks in
- explain the held-out error, the baseline comparison, and the score
- answer a short follow-up about the column currently on screen, with the numeric context pasted into the prompt by the server

The model is not allowed to:

- return the score
- decide the forecast
- see credentials, the `.env` file, or the raw AWS error body
- trigger another Bedrock call from inside its own tool use

No tools on the first version. A follow-up box can be a second `converse` call with the prior paragraph and the new question, still under the daily token budget. That is the "live" behavior: a person can ask about the series they are looking at, and the server answers with Bedrock. It does not require agents, retrieval, or a new frontend framework.

## Sequence inside this area

1. Interface and the local fallback. Delete the `eval` path. Tests with a fake client: bad JSON, extra keys, values outside `[0, 1]`, provider exception.
2. Cache the weight suggestion. Confirm a second click does not call the client.
3. Turn on Bedrock against Nova Micro in the region the credentials already use. Compare ten real replies to the fallback.
4. Switch the paragraph to Haiku only if Micro's answers are not usable. Record the token logs either way.
5. Set the budget alarms the same day the live model id is enabled.
6. Follow-up box in the Analysis page, one extra call, same budget.

Do step 1 in the same pull request as the local CSV fallback. The rest waits until the held-out metric exists, so the paragraph describes a number that was computed on unseen rows.
