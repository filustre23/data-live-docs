On this page

# Migrate Mode reports

Rebuild Mode reports in Hex, including their Liquid parameters, definitions, and Python notebooks.

info

* Requires the [Mode migration skill](https://github.com/hex-inc/hex-skills/tree/main/skills/mode-migration) and the [Hex CLI](/docs/api-integrations/cli) (Team and Enterprise [plans](https://hex.tech/pricing/)).
* The default path uses the [Hex Agent](/docs/explore-data/notebook-view/notebook-agent) and consumes [credits](/docs/administration/credits).
* **Admins**, **Managers**, and **Editors** can use the Hex Agent. Only **Admins** and **Managers** can create or publish Hex [guides](/docs/agent-management/context-management/guides).
* You need a Mode API token and secret, or exported report contents.

Mode queries are already warehouse SQL, so most of the SQL carries over as written. The skill focuses on what Mode wraps around that SQL: Liquid templating, definitions, dataset references, and Python or R notebooks. The Hex Agent then rebuilds the report as a [generative app](/docs/share-insights/apps/generative-apps) on SQL cells you can inspect, and the skill checks the result against the original report.

## Install[​](#install "Direct link to Install")

```
npx skills add hex-inc/hex-skills --skill mode-migration
```

Claude Code:

```
/plugin marketplace add hex-inc/hex-skills



/plugin install mode-migration@hex-skills
```

Start a **new chat**, then try asking to migrate your Mode reports to Hex.

tip

This is different from `hex install agent-skill`, which teaches agents how to use the Hex CLI in general. Use `-g` to install the skill globally, or `-a cursor` / `-a claude-code` / `-a codex` to target a specific agent. You'll also need the [Hex CLI](/docs/api-integrations/cli) (`hex auth login`). Keep filled-in credential files gitignored.

If you want native cells that analysts can maintain without code, install `mode-migration-classic` instead. It builds a classic app and adds a check of the chart specs. Choose it for Report Builder reports, and choose `mode-migration` for custom HTML reports where matching the look matters most.

## What you need[​](#what-you-need "Direct link to What you need")

1. In the installed skill folder, copy `credentials/mode.env.example` to `credentials/mode.env`. Fill in your Mode **workspace slug**, **API token**, and **secret**, and don't commit the filled-in file. You create tokens in Mode under **API Tokens** in your settings.
2. Install and log in to the [Hex CLI](/docs/api-integrations/cli).
3. Know which Hex [data connection](/docs/connect-to-data/data-connections/introduction) the migrated SQL should use, and whether it's the same warehouse Mode queried. The skill matches on warehouse type and database, not on connection names or hosts.
4. **Optional:** Install Playwright for screenshot QA (`pip install playwright && playwright install chromium`). The first run asks you to sign in to Hex and to Mode once; later captures are headless. Skip this if you'd rather review the app yourself.

No API token? Export your report contents (queries and notebook) into one folder instead.

## How it works[​](#how-it-works "Direct link to How it works")

The report's queries, Liquid, and chart definitions are what the skill trusts. Screenshots are just for checking the result.

1. **It finds the right Hex connection.** The skill reads each query's Mode data source and matches it to a Hex connection by type and database. If the warehouse is the same, the SQL ports with only the Mode-specific syntax changed. If you're also switching warehouses, it translates each query to the new SQL dialect.
2. **It fetches the report.** The skill downloads the report definition, each query's SQL, chart definitions, and any Python or R notebook.
3. **It translates what Mode adds around the SQL.** The skill resolves Liquid parameters, definitions, and dataset references so nothing is left dangling.
4. **Hex builds a generative app.** The Hex Agent reads the brief, including colors and number formats from the Mode charts, and creates the app on those SQL dataframes. You'll get a live thread URL so you can watch the build.
5. **The numbers get checked against Mode, then the look.** The skill compares each Hex query to the original Mode query, including every Liquid branch. If you installed Playwright, it can also compare screenshots and iterate.
6. **It writes a Hex guide.** The guide covers each Mode data source and its reusable definitions, so your team can self-serve in Threads. Only **Admins** and **Managers** can publish it. **Editors** can finish the app without this step, or ask an **Admin** or **Manager** to publish the guide.

If the Hex Agent isn't available, the skill can fall back to building native cells itself.

caution

Mode requires you to wrap string parameters in quotes, such as `'{{ @segment }}'`. Hex passes parameters to the warehouse as typed values, so the quotes must be removed. Quotes left in place usually return zero rows without an error. The skill handles this, but check filters on string parameters when you review the pilot.

## Run a migration[​](#run-a-migration "Direct link to Run a migration")

### Choose what to migrate[​](#choose-what-to-migrate "Direct link to Choose what to migrate")

You don't need to bring the whole Mode workspace with you. Ask the skill to list the reports in each space, then pull view counts and last-run dates from Mode's usage reporting if you have access. Per report, capture the name, owner, space, last run, recent views, and the decision it drives.

|  | Bring over | Leave behind |
| --- | --- | --- |
| **Usage** | People run it regularly | Almost no runs in 90 days |
| **Value** | Drives a recurring decision | One-off or "nice to have" |
| **Ownership** | Someone still maintains it | Stale, orphaned, or personal drafts |

Have the owners confirm the buckets, and collapse near-duplicate reports into one. Put the reports you're migrating in one folder so the skill can batch them.

### Start with a pilot[​](#start-with-a-pilot "Direct link to Start with a pilot")

Migrate **one or two** reports all the way through before the rest of the list. Pick something representative and reasonably simple. If you run a second, choose one with a Python notebook or a custom HTML layout.

Then ask something like:

> Migrate this Mode report into Hex. Use the Mode queries as the reference, and check the numbers against Mode before worrying about the look. Finish this one report before the rest of the list.

If a report in a batch fails, the skill records it and keeps going.

### What you'll be asked for[​](#what-youll-be-asked-for "Direct link to What you'll be asked for")

* Mode API credentials, or exported report contents
* The target Hex data connection, when names don't uniquely match, and whether it's the same warehouse Mode used
* A one-time Hex and Mode sign-in, if you're using screenshot QA
* The source for any data that isn't in your warehouse, such as uploaded CSVs or Google Sheets
* A look at the pilot (and each later batch) before you call it done

The default path spends Hex credits. As soon as the Hex Agent starts building, the coding agent should share the thread URL so you can follow along.

## Things that don't map 1:1[​](#things-that-dont-map-11 "Direct link to Things that don't map 1:1")

Worth flagging before a pilot, so nobody expects a pixel-perfect copy:

* **Custom D3 or JavaScript in HTML reports** is rebuilt on a best-effort basis.
* **R notebook cells** are ported to Python, or called out.
* **Maps** rebuild as Python cells.
* **Python cells that call external services or packages** need those packages to be available in Hex.
* **Data from uploaded CSVs, Google Sheets, and Mode helper datasets** isn't in your warehouse, so the skill asks you where it lives now.
* **Parameters that rewrite the query** are mapped to input parameters, and the skill checks every branch of the Liquid logic.

## After you migrate[​](#after-you-migrate "Direct link to After you migrate")

Leave the reference cells that hold the Mode source in the notebook, but don't add them to the app. The SQL stays in cells so analysts can see what changed. Reports that read the same Mode data source should share one Hex [guide](/docs/agent-management/context-management/guides). Refresh it rather than duplicating it per report.

Full instructions are in the skill's [`SKILL.md`](https://github.com/hex-inc/hex-skills/blob/main/skills/mode-migration/SKILL.md).

#### On this page

* [Install](#install)
* [What you need](#what-you-need)
* [How it works](#how-it-works)
* [Run a migration](#run-a-migration)
  + [Choose what to migrate](#choose-what-to-migrate)
  + [Start with a pilot](#start-with-a-pilot)
  + [What you'll be asked for](#what-youll-be-asked-for)
* [Things that don't map 1:1](#things-that-dont-map-11)
* [After you migrate](#after-you-migrate)