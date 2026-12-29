# Smart Data Quality: a Dataiku DSS plugin

**Get a starting set of data quality rules without writing each one by hand.**

Data quality checks are only useful once rules exist, and writing them from scratch is slow. This plugin gives you two ways to get started:

| Tool | What it does | Uses an LLM? |
| --- | --- | --- |
| **Generate Data Quality Rules** (macro) | Profiles one, several or all datasets in a project and creates rules from the statistics | No |
| **Create Business Rules** (agent tool) | Lets an agent turn a plain-English requirement into a rule, after showing how many rows would violate it | Yes, through your agent |

This is a personal side project, not an official Dataiku product, and it is not hardened for production.

## Install

Requires Dataiku DSS 12.0 or higher.

1. Download the latest release from [GitHub Releases](https://github.com/ckwonc/dssPlugin-smart-dq-rules/releases).
2. In Dataiku, go to **Plugins > Add plugin > Upload** and select the file.

See [INSTALLATION.md](INSTALLATION.md) for setup and troubleshooting.

## Generate rules from your data

1. Select a dataset, open the **Actions** menu and choose **Generate Data Quality Rules**.
2. Choose your settings:
   - **Dataset selection:** single, multiple or all datasets
   - **Sample size:** rows to profile (default 10,000)
   - **Strictness:** lenient (5 sigma), balanced (3 sigma) or strict (2 sigma)
   - **Enable rules:** on by default; turn it off to review rules before they run
   - **Skip existing:** skip datasets that already have rules
3. Run the macro, then use the HTML report to open each dataset's **Data Quality** tab and check the results.

Rules cover categorical values and cardinality, numeric ranges and signs, null values, uniqueness, and record and column counts.

## Write a rule in plain English

1. In your project, open **GenAI > Agent Tools**, add **Create Business Rules** and choose a target dataset.
2. Add the tool to an agent.
3. Describe the rule. The agent writes a pandas condition, the tool reports violations on up to 10,000 rows, and you refine it or create it.

```
You:   Flag any orders where the discount exceeds 50%
Agent: df['discount_pct'] > 50 matches 23 rows (0.4%). Create it?
You:   Yes, as a warning
Agent: Created the rule, tagged [BR]
```

(Illustrative numbers.)

## Limitations

- **Review agent-written rules before relying on them.** The tool runs model-written Python with restricted built-ins, which is not a secure sandbox. Use it only with trusted users and data.
- String length and date rules are not yet supported.
- On S3 and Spark datasets, use dataset-level rules only; column rules may error when computed.
- Profiling stops at the first 500 columns.
- The agent tool works on one dataset at a time, without joins or subqueries.

## Feedback

Open an issue on this repository.
