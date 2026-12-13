# Project timeline by month

| | |
|---|---|
| Period | July 2026 to December 2026 (about five months) |
| Related | [Roadmap](02-roadmap-and-milestones.md) · [Development history](../05-development-history.md) · [Changelog](../CHANGELOG.md) · [Decision log](07-decision-log.md) |

## 1. How accurate is this timeline?

Every row says how its date is known. **Git** means a commit with that date exists. **Code** means a dated comment in the source records a real run on that day. **Not recorded** means the work happened in that window but no commit or note fixes the exact month; the window is the narrowest one the evidence supports.

The repository has five commits between 2 July and 28 October (three are README edits). The milestones were built locally and then published together as one large commit on 28 October, so there is no commit-by-commit history for them. This page does not claim a month for any milestone the evidence cannot place.

## 2. Timeline

Milestones M1 to M11 and the hardening batches and sprints (see the [development history](../05-development-history.md)) were built in order between July and October. Which month each one landed in was not recorded, so the rows below do not assign them.

```mermaid
gantt
    title Atlas, July to December 2026
    dateFormat YYYY-MM-DD
    axisFormat %b
    section Build
    v1.0.0 Living Research Workspace    :done, 2026-07-01, 2026-07-02
    Milestones M1 to M11, hardening (months not recorded) :done, 2026-07-03, 2026-10-27
    Compare catalog verified 20 Oct     :done, 2026-10-20, 2026-10-27
    v2.0.0 Platform v2                  :milestone, 2026-10-28, 0d
    section Release
    v2.1.0 Production polish (PR 1)     :done, 2026-11-23, 1d
    v2.1.1 Hosted fixes                 :done, 2026-11-25, 1d
    section After release
    Four-area scope, Groq, reset email  :done, 2026-11-26, 1d
    CI repair                           :done, 2026-12-04, 2d
```

| Month | Phase | What happened | How the date is known |
|---|---|---|---|
| **July 2026** | Start and v1.0.0 | First complete version, the Living Research Workspace (research pipeline, ranking, verification, credibility, brief, notes, chat, history), committed on 2 July. README added the same day and edited on 5 and 14 July. | Git |
| **August 2026** | Milestone build (months per milestone not recorded) | Build continued on the milestones. Groq retired two model IDs on 16 August, which later broke the AtlasBench presets. | Only the 16 August retirement is dated (code comment). The work itself is **not recorded** by month. |
| **September 2026** | Milestone build and first live runs | Build continued. A real research run on 26 September exposed a production failure that was root-caused in configuration. README edited on 11 September. | Git for 11 September; Code for 26 September. Milestone work **not recorded** by month. |
| **October 2026** | Hardening, Compare, release 2.0.0 | Multi-provider Compare with the 24-case grounding suite and the price catalog (verified 20 October), a live run on 25 October. On 28 October the whole platform was published as v2.0.0 with a README rewrite. | Git for 28 October; Code for 20 and 25 October |
| **November 2026** | Polish, first deployment, hosted fixes, scope cuts | 19 Nov: dependency audit. 23 Nov: production polish merged as pull request #1 (v2.1.0), deployed to Render; the Docker and CI failures were fixed the same day. 25 Nov: research crashed on the 512 MB host, so small-host mode (ONNX embeddings, keyword ranking, six sources, light mode), API docs off in production, and v2.1.1; Workflow Studio and Runtime & Control cut. 26 Nov: AI Playground merged with Compare, Groq and free Gemini added, Ask Atlas and benchmark presets fixed, password-reset email added, this management pack written. | Git (23, 25 and 26 Nov); the 19 Nov audit is **not in Git** (recorded in the testing document) |
| **December 2026** | Maintenance | 4 Dec: CI began failing after OpenTelemetry 1.46.0 broke FastAPI. 5 Dec: dependency pinned, CI passed. README edits. Documentation dates reconciled against Git on 11 December. | Git (4 and 5 Dec) |

## 3. Phase durations

| Phase | From | To | Length | Basis |
|---|---|---|---|---|
| v1.0.0 | 2 July | 2 July | 1 day | Git |
| Milestones and hardening (unpublished) | 3 July | 27 October | about 16 weeks | Between two Git dates; effort in that window was not tracked |
| v2.0.0 to first deployment | 28 October | 23 November | 4 weeks | Git |
| First deployment to hosted fixes | 23 November | 25 November | 2 days | Git |
| Hosted fixes to scope reduction and Playground merge | 25 November | 26 November | 1 day | Git |
| Post-release maintenance | 26 November | 5 December | 9 days | Git |

## 4. What the timeline shows

- **A long unpublished build.** About sixteen weeks passed with no published commit. The work was local and then released together, which is why the exact milestone months cannot be shown and why the first hosting test came late (see the [closure report](06-project-closure-report.md#8-lessons-learned)).
- **Fast, evidence-driven fixes once live.** Between 23 and 26 November there were four releases or scope changes, each driven by a failure seen on the live site, not by a plan.
- **Scope reduced twice after release** (25 and 26 November), recorded in the [decision log](07-decision-log.md).
- **No baseline schedule or effort log.** Planned dates were not set at the start, so there is no schedule variance to report and no hours are claimed.
