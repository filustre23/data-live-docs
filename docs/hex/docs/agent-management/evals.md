On this page

# Evals

Measure how reliably the Hex agent answers questions, and track regressions and improvements over time.

info

* Available on the Team and Enterprise [plans](https://hex.tech/pricing/).
* Users need the Admin, Manager, or Editor workspace role to run evals.

Evals enable you to run [threads](/docs/explore-data/threads) with the Hex agent and grade each response against rubrics you define. The rubrics can be designed to review the thread, examine the tools and resources the agent used, and assess not only the correctness of the answer, but also the reasoning that led to it.

A few example use cases for evals include:

* Establishing a baseline for questions the agent should answer reliably
* Testing changes to guides and semantic models before publishing
* Catching regressions in agent behavior
* Measuring consistency, run time, and credit usage
* Comparing performance across context, model, or Governed mode configurations

Eval suites can be created from a Hex thread or defined in a YAML file. If you define your suites in YAML, you can keep them in version control alongside your context files and include them in your development workflows.

Once you [publish your eval suite](#publishing-your-eval-suites), you can manage it in **Context Studio > Evals** or through the Hex CLI. You can also set up a schedule to run the suite regularly and see how it performs over time.

## Terminology[​](#terminology "Direct link to Terminology")

An **eval suite** holds one or more **cases**, each graded by one or more **rubrics**. When you **run** an eval suite, the agent answers each case's prompt in its own thread.

* **Eval suite:** A group of cases and their rubrics.
* **Case:** A single test or question that defines a prompt given to the agent and settings for how the thread should run.
* **Rubric:** A pass/fail check applied to a case. One case can have multiple rubrics. For example, one might verify the agent used the correct resource, while another might check whether the final answer was the expected value.
* **Run:** One execution of an eval suite. You can review results from the original thread, via the [CLI](/docs/api-integrations/cli), or through [Context Studio](/docs/agent-management/context-studio).

## Run your first eval[​](#run-your-first-eval "Direct link to Run your first eval")

info

* Only Workspace **Admins** and **Managers** can create evals within a thread. **Editors** can create and run suites from the CLI.
* Suites created with a thread support a subset of [fields](#write-an-eval-suite). To configure additional fields, write an eval suite in YAML and run it with the CLI.
* Each run uses the permissions of the user who started it.

You can create an eval suite in a thread with the Hex agent, or by creating a YAML file and running it with the Hex CLI.

### With a thread[​](#with-a-thread "Direct link to With a thread")

Within a thread, you can ask the Hex agent to create evals. Give it a topic to cover, paste questions your team commonly asks, or direct it to questions from the current conversation.

The agent scopes the topic, looks up relevant data, and verifies business definitions when needed. It then drafts questions and writes rubrics that explain what a passing scenario includes. You can review and edit these questions, rubrics, and the expected SQL directly in the thread, then select **Save** or **Save and run eval**.

tip

You can also ask the agent to edit an existing eval suite. For repo-synced suites, the agent recommends updated YAML — copy it into your external file, then sync it back to Hex to apply the change.

### With the CLI[​](#with-the-cli "Direct link to With the CLI")

Before you begin, install and authenticate the [Hex CLI](/docs/api-integrations/cli).

Here's an example `first-eval.yaml` file with a single case and one rubric - enough to create and run your first suite. See [Write an eval suite](#write-an-eval-suite) for the full schema.

```
name: My first eval suite



cases:



- id: math-check



prompt: What is 2 + 2?



attempts: 1



rubrics:



- id: says-four



type: judge_final_answer



criterion: Does the final answer say the result is 4?
```

To run the suite:

```
hex eval run ./first-eval.yaml
```

The command returns a suite run ID and a link to the run in Context Studio.

### With a coding agent[​](#bootstrap-prompt "Direct link to With a coding agent")

To build a suite grounded in how your workspace is used, hand this prompt to your coding agent. It walks the agent through installing the Hex CLI, drawing eval questions from your workspace topics and threads, and creating a starter `evals.yaml` for you to run. The agent grounds each judging criterion in your guides, semantic models, or [Verified knowledge](/docs/hex-4-0/knowledge-engine#how-knowledge-is-created) rather than in past agent answers, flags any criterion it can't ground, and checks the criteria with you before writing the file.

info

Bootstrapping from workspace usage requires the Manager or Admin role, which is needed to list workspace topics and threads. Editors can still create and run eval suites by writing `evals.yaml` directly.

Bootstrap prompt

```
You're going to help me bootstrap an eval suite for our Hex agent so we can test and improve our agent's context. Take the questions from how our workspace is actually used, falling back to our key tables where usage is thin. Take what counts as a correct answer from our versioned context, not from how the agent has answered before: past answers are what we're testing, so treating them as the answer key would only lock in current behavior. Follow these steps in order.



1. Check prerequisites. The Hex CLI supports macOS and Linux only; on Windows, run it under WSL. Run `hex --version`. If it's missing, install it:



- macOS: `brew tap hex-inc/hex-cli && brew install hex-inc/hex-cli/hex`



- Linux (or WSL): `curl -fsSL https://hex.tech/install.sh | bash`



Then run `hex auth status`. If I'm not authenticated, stop and tell me to run `hex auth login`; don't authenticate on my behalf. If I have multiple profiles, ask which to use (`hex auth switch <profile>`). This flow needs a Manager or higher role; if a command is rejected as unauthorized, tell me.



2. Install the Hex agent skill and read it. Run `hex install agent-skill` with the flag for your agent environment (`--claude`, `--codex`, or `--path <dir>`), then read the installed SKILL.md, especially the evals section — it documents the `hex eval` commands and how async runs work. For the full `evals.yaml` schema (every case and rubric field), read https://learn.hex.tech/docs/agent-management/evals; the example in step 6 covers the essentials. `hex eval run` validates the file and reports schema errors before starting a run.



3. Find what people actually ask. Hex already classifies threads into workspace topics, so use those instead of inventing categories. Run `hex context topic list --json`, then `hex thread list --topic-ids <id> --num-days 30 -n 100 --json` for each. The list isn't ranked, so rank it yourself by distinct question intent, not raw count: duplicates and our own test/eval runs inflate it, and widen `--num-days` if 30 days looks thin. Pick the 3 to 6 most-used topics and gather about 25 representative threads, reading each with `hex thread get <thread_id> --json` for its `resources` array (the tables and semantic models the agent chose) and `hex thread messages <thread_id> --json` for the conversation, where the agent's replies usually include the SQL it ran. Use threads for which questions get asked and how they're phrased, and as leads on which tables and traps matter. Don't use them as an answer key: they show what our agent did, not whether it was right. Keep notes in a scratch file outside any repo, delete it when you're done, and never copy thread content into evals.yaml. If there are no topics, or usage looks thin, duplicated or synthetic, stop and confirm with me that we should build from expected usage of our key tables instead.



4. Ground each expected answer in versioned context. For each topic or table theme, work out what a correct answer depends on: which tables, metrics, and filters the agent should reach for, and any known traps (dedup rules, excluding test/internal rows, valid-order filters, unit mismatches like cents vs dollars). Every expected source and criterion must trace back to context we author and review:



- Guides: if this repo has a Hex context config (`hex_context.config.json` or `.yaml`), read the guide files it points to. Otherwise ask me where our guides live; the CLI can't read published guides.



- Semantic projects: `hex context semantic-project list --json`, then `hex context semantic-project get <id> --include-fields --json` for their models, measures, and dimensions.



- Verified knowledge: if our workspace uses the Knowledge Engine, Verified knowledge (Context Studio, then Knowledge) is backed by guides, semantic models, or endorsed projects. You can't read it from the CLI, so ask me to check it for anything the first two don't cover.



Don't ground criteria in thread `resources` or SQL, the agent's past answers, or knowledge that isn't Verified: all of these come from the agent we're evaluating. The connection description from `hex connection get` can help you find table names but doesn't establish what's correct. Where a thread disagrees with versioned context, follow the context and note the case, since it likely points at a real gap. If you can't ground a criterion, keep the case only if it's important, mark it with a `# UNGROUNDED: <what's missing>` comment, and list it for me in step 5.



5. Check the judging criteria with me before writing the file. Show me a short table of the cases you plan to write: the prompt, what the rubric will check, and the source that grounds it (guide, semantic model, or Verified knowledge). Call out every ungrounded criterion and every place where threads and context disagree. Ask me to confirm or correct each criterion, and wait for my answers. If I correct a criterion, my answer is its source; if a correction changes something agents should always do, suggest adding it to a guide.



6. Generate `evals.yaml` as a judge-only starter suite. If an `evals.yaml` already exists, show it to me and ask before replacing it. Aim for 5 to 10 cases total. The file has a top-level `name` and a `cases:` list. Each case needs:



- an `id` prefixed by its topic (for example `revenue-mrr-trend`)



- a realistic `prompt`: paraphrased, never copied verbatim, with no customer names or sensitive values



- `attempts` from 1 to 3 by default, up to 5 when measuring consistency (each attempt is a billed thread)



- 1 to 2 `rubrics`, defaulting to `judge_thread`. Give each a yes/no `criterion` naming the expected sources and the trap to avoid, as grounded in step 4 and confirmed in step 5. `judge_thread` grades against the whole conversation, so it can check method: which tables the agent reached for, whether it deduplicated, whether it excluded test rows. Use `judge_final_answer` only when the criterion is about the delivered answer itself, such as whether it states a single number.



For a case with a deterministic answer, you can also give the judge ground truth: add an `expectedSql` block to the rubric with `sql` and `dataConnectionId` keys, taking the `dataConnectionId` from `hex connection list --json` (ask me if it's ambiguous). The query runs at grade time and the judge sees its result alongside the conversation. Only do this with identifiers from versioned context or that I've confirmed. For a strict numeric check with an explicit tolerance instead of a judge's call, see `numeric_value` in the docs from step 2.



If my instructions conflict with your recommendation (for example, building from synthetic threads you'd have skipped, or keeping criteria you couldn't ground), say so, proceed as I ask, and note the suite's trust level in a top-of-file comment. Here's the minimal shape:



name: Starter suite



cases:



- id: revenue-mrr-trend



prompt: "How has MRR trended over the last 6 months?"



attempts: 1



rubrics:



- id: uses-revenue-model



type: judge_thread



criterion: Uses the canonical revenue tables and reports a month-over-month MRR trend.



- id: customers-active-total



prompt: "How many active customers do we have?"



attempts: 1



rubrics:



- id: dedupes-and-excludes-test



type: judge_thread



criterion: Counts distinct customers, deduplicating fragmented ids and excluding test/internal accounts.



7. Don't run the evals yourself. When you're done, tell me to review evals.yaml, including any `# UNGROUNDED` comments, and then start a run with `hex eval run evals.yaml`. Runs are async; results show up in Hex under Context Studio, then Evals (or via `hex eval get <run_id>`). As a next step, to test whether a context change (guides, warehouse descriptions) improves the agent, compare a baseline run against a run using `--preview-id` before publishing the change.
```

## Review results[​](#review-results "Direct link to Review results")

You can review results via the original thread, **Context Studio > Evals**, or through the CLI.

### In Context Studio[​](#in-context-studio "Direct link to In Context Studio")

In **Context Studio > Evals**, you can see a list of eval suites that have been run in your workspace. It includes a high-level overview of each suite as well as information on its latest result.

You can select an eval suite to see associated runs. This includes the results, model, agent, who ran each suite, run time, credits, and more.

You can also select multiple runs to compare them side by side — for example, to compare the same suite using published context versus a Context Preview.

You can select a run to see more details around each of its cases: the prompt, each rubric's verdict, and the judge's reasoning on why it passed or failed. There's also additional metadata on the number of attempts, run time, credit usage, and model. You can also open the underlying thread for more information on how the agent reached its answer.

### In the CLI[​](#in-the-cli "Direct link to In the CLI")

To find a run, use `hex eval list`. It returns the most recent runs in your workspace along with their run IDs, suite IDs, status, pass and fail counts, etc.

Use `hex eval get <suite_run_id>` to see a suite-level summary and results for each case.

Use `hex eval case get <case_run_id>` to dig into a single case. This shows each rubric's verdict, the judge's reasoning, and a link to the underlying thread.

Append `--json` to any command for machine-readable output.

### Understand case results[​](#understand-case-results "Direct link to Understand case results")

* **Pass**: All rubrics passed.
* **Fail**: At least one rubric failed.
* **Error**: The case could not be run or graded. For example, this could occur because a required resource was unavailable or the workspace was out of credits.
* **Canceled**: The case was still running when the suite run was canceled.
* **Skipped**: The case was excluded from a partial run.

There are two settings that can be defined when creating an eval suite through a YAML file that can impact how a case's result is calculated:

* **Warn-only rubrics**: A rubric can be marked `warnOnly`. It is still graded and reported, but it never causes a case to fail or error. See [Warn-only rubrics](#warn-only-rubrics).
* **Multiple attempts**: Each case can run 1 to 5 attempts. Each attempt is graded independently - if there's one attempt, that attempt must pass. If there are multiple attempts, the case can tolerate one failed attempt and still pass.

If any attempt errors, the case is marked **Error**, regardless of how many other attempts pass. The Hex agent is non-deterministic, so the same prompt can produce different responses across runs. Multiple attempts help distinguish a one-off failure, which is tolerated, from a repeated failure that causes the case to fail. Note that more attempts use more AI credits and take longer to run.

### Cancel a run[​](#cancel-a-run "Direct link to Cancel a run")

A run that's still in progress can be canceled, either from its run page in Context Studio or from the CLI:

```
hex eval cancel <run_id>
```

Canceling stops any cases that haven't finished. Cases that already completed keep their grades, and the run keeps a partial summary of those results. Cases that were still running are marked Canceled.

## Design helpful evals[​](#designing-useful-evals "Direct link to Design helpful evals")

Good evals reflect real questions your team expects the Hex agent to answer. A strong suite usually includes two kinds: baseline evals that guard what already works, and hill-climbing evals that test harder questions the agent can't reliably answer yet.

**Baseline evals** are questions you expect to pass consistently — the canonical facts and definitions your business depends on. Use them to test context changes before publishing and to monitor the ongoing health of the agent in production. This can catch changes caused by dependencies that evolve separately from your published context, such as referenced projects or MCP servers. A few examples:

* Core metric values — a known value for an important business metric: “What was our ARR in March 2024?”
* Canonical definitions — a shared definition the agent should always apply: "How do we define an active customer?"
* Methodology and rules — questions whose correct answer depends on applying the right filters and fields: "How many active customers do we have today?"

Because these usually have a knowable answer, they pair well with a `numeric_value` or `judge_final_answer` [rubric type](#rubric-types). Run them before publishing context changes, and periodically against published context to catch regressions.

**Hill-climbing evals** are harder, aspirational questions the agent isn't expected to answer reliably yet. Use them to track improvement as you build out your context.

They’re especially useful in a test-driven workflow: write the eval first, then iterate on your guides and semantic models until the agent can pass it consistently. The eval defines the target, and the pass rate shows whether your changes are moving the agent toward it.

The goal is to improve these cases over time without regressing your baseline cases.

## Write an eval suite[​](#write-an-eval-suite "Direct link to Write an eval suite")

info

Evals created in a thread include `judge_thread` rubrics only (up to two per question) and one attempt per question. For other rubric types, warn-only rubrics, multiple attempts, measures, Governed mode, and model selection, define your eval suite in YAML.

When you define an eval suite in YAML, the file requires a `name` and at least one case. Each case requires an `id`, a `prompt`, an `attempts` count, and at least one rubric.

The example below shows the available suite and case settings, along with all three [rubric types](#rubric-types).

```
name: "March MAU checks"



id: march-mau-checks



threadOptions:



governedMode: true



cases:



- id: mau-detailed



prompt: "How many monthly active users did we have in March 2024?"



attempts: 1   # 1 to 5; re-runs the case to show variance



attachments:  # optional



dataConnectionId: "dc_123"



tableIds:



- "dst_123"



- "dst_456"



projectIds:



- "prj_123"



rubrics:



# judge_thread: LLM judge over the whole conversation



- id: counted_distinct_users



type: judge_thread



criterion: "Did the agent count distinct users rather than sessions?"



# judge_final_answer: LLM judge over the final answer only.



- id: states_the_number



type: judge_final_answer



criterion: "Does the final answer give a single MAU number?"



expected: "18432" # optional ground truth



# A diagnostic check: measured and reported, but it can't fail the case.



- id: cites_a_source



type: judge_final_answer



criterion: "Does the final answer name the table it queried?"



warnOnly: true



# numeric_value (literal target): compare a number within tolerance



- id: mau_matches



type: numeric_value



target: 18432



tolerancePercentage: 1



# numeric_value (SQL ground truth): target computed from a query



- id: mau_matches_sql



type: numeric_value



target:



sql: "SELECT count(distinct user_id) FROM events WHERE date_trunc('month', ts) = '2024-03-01'"



dataConnectionId: "dc_..."



timeoutSeconds: 30      # optional, max 120
```

### Suite-level fields[​](#suite-level-fields "Direct link to Suite-level fields")

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `name` | Yes | string | Suite name. Used to derive `id` when `id` is omitted. |
| `cases` | Yes | array | The suite's cases. At least one is required. |
| `id` | No | string | Stable identifier used to group runs of the same suite. Derived from `name` when omitted. |
| `modelSelection` | No | object | Pins the agent `model` and `effortLevel` for the suite. See [Compare models](#compare-models). |
| `threadOptions` | No | object | Default thread settings for cases that omit `threadOptions`. See [Test Governed mode settings](#test-governed-mode-settings). |
| `caseRunSelection` | No | object | Runs only certain cases or excludes them. Set either `only` or `except` to a non-empty array of case IDs, not both. |

Eval suite limits:

* A suite can contain up to 100 cases
* Each case can run 1 to 5 attempts
* Each case can have up to 15 rubrics
* A workspace can have up to 3 runs in progress at once

Suite IDs

Runs with the same suite ID are grouped together, allowing you to track a suite’s results over time and filter them with `hex eval list --suite-id`.

If you don’t set an `id`, Hex derives one from the suite `name`. Renaming a suite without an explicit `id` creates a new suite grouping and separates it from earlier runs.

Use `hex eval suite ids --search <string>` to find existing suite IDs in your workspace.

### Case-level fields[​](#case-level-fields "Direct link to Case-level fields")

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | Yes | string | Unique identifier for the case within the suite. |
| `prompt` | Yes | string | The question given to the agent. |
| `attempts` | Yes | number | How many times to run the case, 1 to 5. No default. See [Multiple attempts](#understand-case-results). |
| `rubrics` | Yes | array | One or more rubrics to grade the case. See [Rubric types](#rubric-types). |
| `attachments` | No | object | Resources to expose to the agent up front. See [Attach context to a case](#attach-context-to-a-case). |
| `threadOptions` | No | object | Thread settings for this case. Replaces the suite's `threadOptions` for this case only. See [Test Governed mode settings](#test-governed-mode-settings). |

### Rubric types[​](#rubric-types "Direct link to Rubric types")

Choose a rubric type based on what you want to check.

* `judge_thread` — grades the agent's outcome against the criterion using the full thread, including messages, tool activity, and the final answer. Use this to check how the agent arrived at its answer, such as whether it used the expected table or business definition.
* `judge_final_answer` — the same judge, but it sees only the agent's final answer. Use this to check the delivered result itself.
* `numeric_value` — checks whether the number from the agent's answer matches a target value or SQL ground truth, within the configured tolerance.

#### Fields for `judge_thread` and `judge_final_answer`[​](#fields-for-judge_thread-and-judge_final_answer "Direct link to fields-for-judge_thread-and-judge_final_answer")

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | Yes | string | Unique identifier. |
| `title` | No | string | Short display name for the rubric, separate from its `id`. |
| `type` | Yes | `judge_thread` or `judge_final_answer` | `judge_thread` evaluates evidence from the full thread. `judge_final_answer` evaluates only the final answer. |
| `criterion` | Yes | string | What the judge checks for, written as a clear pass/fail question or statement. |
| `expected` | No | string | An optional description of the correct answer to grade against. |
| `expectedSql` | No | SQL target | An optional query whose result is the correct answer to grade against. |
| `warnOnly` | No | boolean | Default `false`. Grade and report this rubric without letting it fail or error the case. See [Warn-only rubrics](#warn-only-rubrics). |
| `measure` | No | string | Groups this rubric with others checking the same quality, so they roll up into one rate. Lowercase kebab-case or snake\_case. See [Measures](#measures). |

`expected` and `expectedSql` can be used together. When both are set, the judge sees your description alongside the query result.

#### Fields for `numeric_value`[​](#fields-for-numeric_value "Direct link to fields-for-numeric_value")

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | Yes | string | Unique identifier. |
| `type` | Yes | `numeric_value` | — |
| `target` | Yes | number or SQL target | Fixed number, or a query run at grade time. See [SQL target for `numeric_value`](#numeric-value-sql-target). |
| `tolerancePercentage` | No | number | Allowed difference as a percent of `target`. Default 1. Applies even when `absoluteTolerance` is set. |
| `absoluteTolerance` | No | number | Allowed difference as a fixed amount, in the target’s units. Checked in addition to `tolerancePercentage`, not instead of it — a value passes if it's within either. For an exact match, set both `absoluteTolerance: 0` and `tolerancePercentage: 0`. |
| `outputFormat` | No | `int` or `float` | Default `float`. |
| `strictHeadline` | No | boolean | Default `true`. Grades the number identified as the answer’s primary result, and fails the rubric if no primary result can be identified. Set to `false` to pass when any number in the response matches the target. |
| `extractionGuidance` | No | string | Hint for which number to grade when the answer has several, e.g. "the enterprise ARR, not total ARR". |
| `warnOnly` | No | boolean | Default `false`. Grade and report this rubric without letting it fail or error the case. See [Warn-only rubrics](#warn-only-rubrics). |
| `measure` | No | string | Groups this rubric with others checking the same quality, so they roll up into one rate. Lowercase kebab-case or snake\_case. See [Measures](#measures). |

#### SQL target for `numeric_value`[​](#numeric-value-sql-target "Direct link to numeric-value-sql-target")

To compute the target from a query at grade time, set `target` to a SQL target instead of a number.

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `sql` | Yes | string | Query that returns the target value. Must return exactly one row. |
| `dataConnectionId` | Yes | string | Data connection to run the query on. |
| `timeoutSeconds` | No | number | Query timeout in seconds, 1-120. |
| `column` | No | string | Name of the result column that holds the target value. When omitted, the query must return exactly one column. |

Without `column`, the query must return exactly one row and one column. If you want to keep supporting columns in the query, such as the numerator and denominator behind a rate, set `column` to the name of the column to compare. The query must still return exactly one row, but it can return any number of columns.

```
rubrics:



- id: pass_rate_matches



type: numeric_value



target:



sql: |



SELECT



COUNT_IF(passed) AS passed_users,



COUNT(*) AS total_users,



ROUND(COUNT_IF(passed) / COUNT(*) * 100, 2) AS pass_rate_pct



FROM decisions



dataConnectionId: "dc_..."



column: pass_rate_pct
```

Hex matches the `column` name exactly first, then case-insensitively. Snowflake returns unquoted identifiers in upper case, so `column: pass_rate_pct` matches the `PASS_RATE_PCT` column that Snowflake returns for the query above.

A rubric that sets `column` errors with the reason `SQL_TARGET_NOT_SCALAR` when:

* No column in the result has that name. The error message lists the columns the query returned.
* More than one column matches the name.
* The query returns more than one row, or no rows.

`column` applies to `numeric_value` targets only. A judge rubric's `expectedSql` doesn't take `column`, because the judge sees the whole query result.

#### Warn-only rubrics[​](#warn-only-rubrics "Direct link to Warn-only rubrics")

Any rubric can set `warnOnly: true`. It is graded and reported like any other rubric, but it cannot fail or error its case, so a check that does not pass will not lower your suite's pass rate.

```
rubrics:



- id: cites_a_source



type: judge_final_answer



criterion: "Does the final answer name the table it queried?"



warnOnly: true
```

Use it for diagnostic checks: things worth measuring and tracking over time, but that should not decide whether a case passes. It also lets you trial a new rubric on real runs, so you can see how often it would fire before it can fail a case. Omit the field and the rubric counts toward the case result as normal.

This covers grading errors as well as failures. If a warn-only rubric cannot be graded at all, for example because the judge call fails, the case is still unaffected.

Every case needs at least one rubric that is not warn-only. A case whose rubrics are all warn-only is rejected when you submit the suite.

### Measures[​](#measures "Direct link to Measures")

A measure groups related rubrics across cases, so you can see how often the agent passed that type of check across the whole suite.

For example, several cases might include rubrics that check whether the agent used the correct tables or definitions to reach its answer. If those rubrics all use the `correct-method` measure, you can see how often the agent passed that check across the suite instead of reviewing each rubric individually.

Measures are optional. A suite without measures works the same way as a suite with them.

You can add `measure` to any type of rubric:

```
rubrics:



- id: counted_distinct_users



type: judge_thread



criterion: "Did the agent count distinct users rather than sessions?"



measure: correct-method
```

A rubric can have at most one measure, and the same measure can be used across multiple rubrics and cases. Measure names are lowercase kebab-case or snake\_case and must start with a letter.

Measures are scoped to a suite. Measure names are user-defined rather than selected from a predefined list, so it’s important to use them consistently within a suite. Here are some suggested measures:

| Measure | Checks |
| --- | --- |
| `objective-met` | The agent answered the question that was asked. |
| `correct-method` | It got there the right way — right tables, filters, and definitions. |
| `answer-grounded` | The answer is backed by what the agent actually queried. |

These are examples, not predefined values. We recommend naming measures so that a passing check represents a positive outcome. That way, a higher pass rate consistently means better performance.

Renaming a measure starts its history over

A measure is identified by its exact string name. If you rename a measure, results recorded under the old name will not be included in the new measure's history.

A measure's pass rate shows how often the rubrics tagged with that measure passed. Every tagged rubric counts equally within its case, and every case counts equally across the suite, however many attempts it ran. Tagging more rubrics with the same measure, or running more attempts, adds confidence rather than weight. Checks that errored or were not graded are excluded rather than counted as failures.

Warn-only rubrics still contribute to a measure's pass rate. This lets you track a check across the suite without making it affect whether the case passes. As a result, a case can pass even if one of its measures has a pass rate below 100%.

Once a suite defines measures, their pass rates appear with the rest of the run results in the CLI and on the Evals pages in Context Studio.

### Attach context to a case[​](#attach-context-to-a-case "Direct link to Attach context to a case")

Use `attachments` to point a case to specific resources — a data connection, tables, semantic datasets or views, or projects. This gives the agent that context up front, the same way @-mentioning a resource does in a normal thread.

You must have access to whatever you reference, or the run errors with UNAUTHORIZED.

| Field | Type | Notes |
| --- | --- | --- |
| `dataConnectionId` | string | Data connection to expose to the agent |
| `tableIds` | string[] | Specific data-source tables |
| `semanticDatasetIds` | string[] | Semantic datasets |
| `semanticViewIds` | string[] | Semantic views |
| `projectIds` | string[] | Hex projects |

To choose which data sources the agent should use, configure [Governed mode](#test-governed-mode-settings).

## Test changes before publishing[​](#test-changes-before-publishing "Direct link to Test changes before publishing")

You can run evals for different context previews, Governed mode settings, or models and compare how the agent performs with and without the change.

### Context changes[​](#test-context-changes-before-publishing "Direct link to Context changes")

Evals are especially useful when you run them against a **Context Preview** — a sandboxed fork of your context — before a change reaches production. This mirrors a normal software workflow: fork, change, test, then publish.

If you're using Context Studio, you can open the preview in the [Context Workbench](/docs/agent-management/context-management/guides#context-workbench), choose an eval suite to run against it, and select **Run**.

If you're using the CLI:

1. Edit your guides or semantic models locally.
2. Run `hex context preview` from a git repository that has a `hex_context.config.json` at its root. This uploads the current working tree to an ephemeral context branch and prints a Preview ID and link.
3. Run `hex eval run <file> --preview-id <preview_id>` to run your suite against that preview instead of published context.
4. Compare to a baseline run (the same suite with no `--preview-id`) to see whether the change caused any regressions, or improved your hill-climbing evals.
5. When you’re ready to publish, run `hex context publish <preview_id>`. Replace `<preview_id>` with `-` to use the last preview created in this session.

### Governed mode settings[​](#test-governed-mode-settings "Direct link to Governed mode settings")

info

You can configure Governed mode only when creating an eval suite from a YAML file.

To use your workspace's current [Governed mode](/docs/agent-management/governed-mode) configuration, set `threadOptions: { governedMode: true }`. Changes to workspace settings during a run can affect its results.

#### Test a potential Governed mode configuration[​](#test-a-potential-governed-mode-configuration "Direct link to Test a potential Governed mode configuration")

Admins can use `governedModeAccess` to test a potential Governed mode configuration without changing workspace settings. You can also ask your coding agent to write this configuration using the access types below.

In **Settings > Governed mode**, select **Test with evals**. The dialog shows **Current workspace settings**, or **Your unsaved changes** if you have adjusted your selections. Copy the YAML snippet, which includes the UUIDs of any selected statuses.

You do not need to save changes to test them with evals. Saving applies the settings immediately to new agent responses for everyone using Governed mode in your workspace.

Place `threadOptions` above `cases` in your YAML file to set a suite-level default. For example, this configuration uses semantic models only:

```
threadOptions:



governedModeAccess:



WAREHOUSE_DATA:



type: NONE



SEMANTIC_MODEL:



type: ALL



PROJECT:



type: NONE
```

All three asset types are required. Each accepts one of these access types:

| Type | Sources included |
| --- | --- |
| `ALL` | All sources of that type. |
| `ENDORSED` | Sources with an endorsed status. |
| `STATUSES` | Sources with one of the statuses listed in `statusIds`. |
| `NONE` | No sources of that type. |

For `STATUSES`, include a non-empty `statusIds` list of workspace status UUIDs. Run `hex statuses list` to find status IDs, names, and whether each status is endorsed. Use `hex statuses list --json` for JSON output.

Providing `governedModeAccess` enables Governed mode, so `governedMode: true` is optional. Combining it with `governedMode: false` is rejected.

You can also place `threadOptions` inside a case to override the suite's settings for that case only. The case's options replace the suite's options without merging fields.

For example, this case runs without Governed mode. Cases that omit `threadOptions` still use the suite-level default:

```
cases:



- id: mau-without-governed-mode



prompt: "How many monthly active users did we have in March 2024?"



attempts: 1



threadOptions:



governedMode: false



rubrics:



- id: states-the-number



type: judge_final_answer



criterion: "Does the answer give a monthly active user count?"
```

The configuration is saved with the run and used for every attempt, even if workspace settings change. It does not freeze data, permissions, endorsements, or status assignments.

The deprecated `endorsedMode` option remains supported as an alias for `governedMode`. If both are set, `governedMode` takes precedence.

### Model selection[​](#compare-models "Direct link to Model selection")

info

You can set a model in a suite's YAML definition or with CLI flags when starting a run. Eval suites created from a thread use your workspace's default model.

You can pin a model and effort level for a single run in the CLI:

```
hex eval run ./my-suite.yaml --model <model_name> --effort medium
```

`--model` and `--effort` must be provided together. Valid effort levels are low, medium, high, xhigh, and max.

You can also set a default model and effort level in the suite definition when using a YAML file:

```
name: "March MAU checks"



id: march-mau-checks



modelSelection:



model: <model_name>



effortLevel: medium



cases:



# ...
```

If both are provided, the CLI flags override the suite’s modelSelection. If neither is provided, the run uses your workspace default. The selected model must be available in your workspace.

## Publish eval suites[​](#publishing-your-eval-suites "Direct link to Publish eval suites")

info

* Workspace **Admins** or **Managers** can publish evals.

You can sync your eval suites stored in your repo via the Hex CLI or third-party CI like GitHub Actions. See [Context Sync](/docs/agent-management/context-management/context-sync) for more details. Eval suites saved from a thread are published in Hex automatically.

Once you have published your eval suites, you can trigger a one-off run using the latest published eval suite or set up a schedule to run the suite on a periodic basis.

You can trigger a run via the CLI using the eval suite ID to run the latest published version of the suite. The eval suite ID is the `id` field in the eval suite YAML definition. If no `id` field is present, the `name` is converted into an ID (e.g. `name: "My Eval Suite"` becomes `id: my-eval-suite`).

```
hex eval run --suite-id <eval_suite_id>
```

You can see all published suites in Context Studio, or using the `hex eval suite list` command, and see all runs from a published suite with `hex eval list --suite-id <suite_id>`.

### Set up a schedule[​](#setting-up-a-schedule "Direct link to Set up a schedule")

You can also set up a schedule on a published eval suite. Scheduled evals always run the latest version of an eval suite. You must be a Manager or Admin to set up and run a scheduled eval.

Scheduled evals run on a fixed schedule — daily, weekly, or monthly — within a 2-hour delivery window you select at setup. Hex uses these windows to distribute load across the platform. Pick a cadence in the schedule selector, choose the day and time the eval should run, and then save your schedule.

You can also configure scheduled evals via the CLI using the following commands:

* `hex eval schedule create <suite_id> --cadence <daily|weekly|monthly> --start-hour <start_hour> --timezone <timezone>`
  + valid start-hour choices are: `6`, `8`, `10`, `12`, `14`, `16`, `18`, `20`, `22`, where each has a 2 hour window, except for 22hrs which is anytime between 22hrs and 6hrs the following day.
  + timezone is an IANA timezone (e.g. `America/Los_Angeles` or `Europe/London`)
  + if specifying weekly, you must also specify a `--day-of-week`
  + if specifying monthly, you must also specify a `--day-of-month`
* `hex eval schedule update <schedule_id>`
* `hex eval schedule delete <schedule_id>`
* `hex eval schedule get <schedule_id>`
* `hex eval schedule list`

## Billing[​](#billing "Direct link to Billing")

Running an eval suite consumes [credits](/docs/administration/credits) as each case runs a real agent thread and has an LLM judge grade the response. Both are included in credit usage.

Hex uses the credits of the user who starts the run first, then draws from the workspace’s shared credit pool if needed.

#### On this page

* [Terminology](#terminology)
* [Run your first eval](#run-your-first-eval)
  + [With a thread](#with-a-thread)
  + [With the CLI](#with-the-cli)
  + [With a coding agent](#bootstrap-prompt)
* [Review results](#review-results)
  + [In Context Studio](#in-context-studio)
  + [In the CLI](#in-the-cli)
  + [Understand case results](#understand-case-results)
  + [Cancel a run](#cancel-a-run)
* [Design helpful evals](#designing-useful-evals)
* [Write an eval suite](#write-an-eval-suite)
  + [Suite-level fields](#suite-level-fields)
  + [Case-level fields](#case-level-fields)
  + [Rubric types](#rubric-types)
  + [Measures](#measures)
  + [Attach context to a case](#attach-context-to-a-case)
* [Test changes before publishing](#test-changes-before-publishing)
  + [Context changes](#test-context-changes-before-publishing)
  + [Governed mode settings](#test-governed-mode-settings)
  + [Model selection](#compare-models)
* [Publish eval suites](#publishing-your-eval-suites)
  + [Set up a schedule](#setting-up-a-schedule)
* [Billing](#billing)