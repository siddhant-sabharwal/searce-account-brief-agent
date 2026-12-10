# Searce Account Research Agent

Turns a company name or India-focused segment into a six-stage account research brief.
Connects public evidence to Searce use cases, buyer outreach and a Solutions Consultant handoff.

## Why it exists

A technology announcement can be a reason to start discovery. The brief helps the sales team establish what the company has publicly disclosed, identify a workflow worth investigating and decide what to measure before proposing an engagement. It follows Searce's principle: "Outcomes baselined before, verified after."

## Project files

| File | Purpose |
|---|---|
| `system-prompt.txt` | The six-stage account research workflow and evidence rules |
| `searce.txt` | Searce practices, partners, proof points and core principle |
| `icp.txt` | India ideal customer profile, qualification triggers and disqualifiers |
| `personas.txt` | Buyer metrics, concerns and example openers |
| `examples/hul-marico-dabur.md` | The full sample brief for three India FMCG accounts |
| `.gitignore` | Python environments, caches, local secrets and build outputs |

## How to run it

1. Open an AI assistant with web search enabled.
2. Set `system-prompt.txt` as the assistant's instructions. In a regular chat, paste it as the first message.
3. Attach `searce.txt`, `icp.txt` and `personas.txt`. If attachments are unavailable, paste their contents with the filenames as headings.
4. Send a company name. For a sector-level request, specify the geography and shortlist size when you have a preference.
5. Save the resulting brief as Markdown. Check the source links and verify any discovery assumptions before using the outreach copy.

The workflow runs in a web-enabled assistant. It has no Python installation or CLI requirements.

## Sample input

```text
FMCG companies in india
```

## Sample output

The assistant selected Hindustan Unilever, Marico and Dabur. The output below is an excerpt from the [full six-stage brief](examples/hul-marico-dabur.md).

| Account | Fit | Workflow to test |
|---|---|---|
| Hindustan Unilever | 7/10, Medium confidence | Distributor order exceptions |
| Marico | 6.5/10, Medium confidence | Project SETU onboarding |
| Dabur | 6/10, Medium confidence | Packaging purchase-order exceptions |

Each account's output includes three tailored buyer openers, a three-touch cadence and five lines for the Solutions Consultant.

## Limits

- Public sources can establish announced programmes and disclosed results. Internal baselines, buying authority, cloud deployments and partner scope can remain unverified.
- Fit scores are research judgments. A sourced trigger supports a hypothesis for discovery. It does not establish that the company has the hypothesised pain.
- Searce proof points describe prior work and carry no guarantee of results for a prospect.
- The example is a point-in-time brief. Refresh sources and leadership details before using it for outreach.
