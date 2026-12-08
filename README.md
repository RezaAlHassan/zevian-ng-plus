# Zevian

Zevian is an AI tool that helps sales managers understand why their team's performance changed. It does not score employees. It flags a change, shows the evidence behind possible causes, and leaves the decision to the manager.

**Live prototype:** https://zevian-v3.netlify.app/

![Zevian finding with evidence and manager context](outputs/zevian-review-context-qa.png)

## The problem

In interviews with more than 10 sales managers, the main risk was not a wrong number. It was a confident conclusion without context. Managers would not act on an AI result they could not trace back to its source, and many trusted their own knowledge of the team first.

## How Zevian works

1. **Performance data creates findings.** Zevian compares each period with a baseline and flags meaningful changes, for example "Meetings booked declined 24%".
2. **Evidence explains them.** It combines performance data with outreach activity, such as sequence changes and reply rates, to suggest possible causes. Each link is labelled as observed or possible, with its source records.
3. **Managers add context.** A manager can add what the data cannot show ("I had fewer lead blocks this week because of onboarding calls") or request context from the employee.
4. **Managers decide.** Each finding stays a hypothesis until the manager reviews or dismisses it.

## Design principles

- No overall employee score.
- Every finding points back to its source records.
- Automated matches carry a confidence value and an audit trail.
- Calculations are deterministic and reproducible. AI interprets messy context and explains findings. It does not calculate the performance signal.
- Context can explain or challenge a finding, but cannot create one on its own.

More detail: [BACKEND_IMPLEMENTATION.md](BACKEND_IMPLEMENTATION.md)

## Status

Interactive front end prototype with sample data. Built and designed by Reza Al Hasan ([portfolio](https://rezaalhasan.space/)).

---

## Development notes

The main page is [outputs/zevian-manager-workflow.html](outputs/zevian-manager-workflow.html). Future prototype changes belong in this HTML file and its linked files under `outputs/assets/`.

The current prototype opens straight to three findings, with two unread and one read on a fresh visit. Upload and column matching are temporarily hidden and bypassed. Each finding has its own evidence tabs. The prototype saves its read status, context and decisions under `zevian_findings_prototype_v1`; earlier imported reviews remain in their old storage key and cannot replace the current examples. The import code is retained for future use.

### Deploy on Netlify

Import `RezaAlHassan/zevian-ng-plus` from GitHub into Netlify:

- Production branch: `main`
- Base directory: leave empty (repository root)
- Build command: leave empty
- Publish directory: `outputs`

The repository's `netlify.toml` sets the publish directory. `outputs/_redirects` serves `zevian-manager-workflow.html` at the site homepage without creating a second HTML file. The original `/zevian-manager-workflow.html` URL also works.

Once the GitHub connection and automatic builds are enabled, each push to `main` deploys the latest committed HTML and assets. Local edits must be committed and pushed before they appear online.

For a one-time manual deployment, drag the entire `outputs` folder into Netlify's manual deployment area. Manual uploads do not enable automatic updates; connect GitHub for that.

### Local preview

From the repository root:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/outputs/zevian-manager-workflow.html`.

Browser checks are described in [outputs/tests/README.md](outputs/tests/README.md).

