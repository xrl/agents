---
name: browse-flows
description: Drive a web UI from a script, not from model click-read loops. A flow file lists page states. The runner matches the live page to one state, acts, traces every step, and yields a decision packet to the owning agent when a page is unknown or ambiguous, then resumes. Use it to repeat a walk through a website, an admin console or app settings in a Playwright browser (playwright-cli), on the Mac or in a VM. It is not authority to sign in or to click consent, payment or permission buttons: those always wait for the human.
---

# browse-flows

`scripts/browse_flow.py` runs a **flow**: a TOML file of page **states**. Each state has a `match` (host, path regex, visible text, required controls by role and name) and a `do` (click, fill or press). The runner loops:
1. fingerprint the page;
2. match exactly one state;
3. act;
4. append a trace step.

It continues until a `done` state or a **yield**. States match on what the page shows, not on step order, so a rerun with `--run` resumes from wherever the page is, and an unexpected page or dialog is just one with no state yet.

Stdlib Python 3.11+ (`tomllib`). It drives an existing `playwright-cli` session through `run-code`.

## Run

```sh
SK=$HOME/.claude/skills/browse-flows BF=$SK/scripts/browse_flow.py FLOW=$SK/flows/iana-reserved-domains.toml
python3 -I "$BF" check "$FLOW"
playwright-cli -s=walk open https://www.iana.org/help/example-domains   # a browser of your own
playwright-cli -s=walk eval '() => { window.name = "walk" }'            # name its tab
python3 -I "$BF" run "$FLOW" --tab walk [--dry-run]
playwright-cli -s=walk close                                            # when the flow is done
```

The example walks three public pages of www.iana.org and changes nothing. It has no state for the second page, so the first run stops there with exit 75. [Answer it](#yield-and-resume) with `--click N`, where N is the "Root Zone Management" link in `yield.json`, and rerun with `--run <run-dir>`: it finishes with exit 0.

- **`--tab`:** the `playwright-cli` session to drive. Its current tab must carry `window.name == <tab>`. The runner refuses `dekopon` (the owner's controller) and any tab whose name doesn't match.
- **`--var name=value`:** a value for a `fill`, if the flow declares any under `[vars]`. Never a password or a login code.
- **`--dry-run`:** fingerprint and match only, never acting or navigating. It doubles as the read-only preflight before a live run.
- **Traces** go to `--trace-dir` (default `~/.cache/browse-flows/<flow>-<ts>/`, 0700): `trace.jsonl`, `yield.json`, `decision.json` and `learned.jsonl`.

Exit codes: **0** done (a `--dry-run` always ends with 0; read its `reason`), **75** yielded, **3** aborted, **4** owner timeout, **2** usage or flow error.

## Yield and resume

The runner yields when:
- no state matches, or more than one does;
- a dialog is open that no matching state names;
- the page changed between a state's steps, or between reading and acting;
- the host is off the flow's allowlist;
- an action's target isn't unique;
- the page doesn't change after acting;
- a `secret` state needs a value;
- or `--max-steps` is reached.

It writes `yield.json`: the reason, the page (host, path, headings, numbered controls `[n, role, name]`) and its signature. Then it exits 75. To wait without blocking, run the command in the background and read `yield.json` when it exits.

The owning agent reads the packet, decides, and answers with one command:

```sh
python3 -I "$BF" decide <run-dir> --click N           # or --fill N --var NAME
python3 -I "$BF" decide <run-dir> --owner --says "approve the prompt in the tab"
python3 -I "$BF" decide <run-dir> --learn state.json  # a new state, applied now and kept for this run
python3 -I "$BF" decide <run-dir> --abort
```

Then it reruns the same `run` command with `--run <run-dir>`. A resumed run never navigates; it picks up on the live page. A decision is bound to the page signature: host, path, controls in order, and for `--click` and `--fill` the page's words too. If any of them has changed, the decision is ignored (traced as `decision-stale`) and the runner yields again. On a page whose words never hold still, such as a countdown, answer with `--learn`.

The runner refuses an agent's `--click` or `--fill` on a page that matches an owner-kind state, that shows a password, login code or card field it knows, or that is off the host allowlist (traced as `decision-refused`), and waits for the owner instead.

**You are the only guard on a page no state names.** The runner can't tell that an unknown page asks for consent, a payment, a permission or a sign-in unless it shows such a field. It knows login code and card fields by their `autocomplete` or by common words in their name or label, so one with other words or none gets past it. It lists no controls inside an iframe, reads no fields in a frame that takes over a second to load, and sees a popup only if the page marks it as a dialog. When a page asks for any of these, answer `--owner`, never `--click`, `--fill` or `--learn`.

**A secret state** is for a value the owner gave you to store, such as an API key in a settings form, and never for a sign-in: the owner types passwords and login codes. Only the flow file can add one, not `--learn`. It yields `secret fill`. Fill the field out of band with your own clipboard helper, then `decide --click <submit>` and resume. A secret page's headings and control names are never traced or put in the packet, only the roles in page order, so look at the page to see which button is the submit.

**Learning:** a `--learn` state lands in `learned.jsonl`. Copy it into the flow file in a reviewed commit, so the next run doesn't yield there. Yields per run is the metric; a flow is settled after several consecutive runs with none.

## Flow file

```toml
name = "report-request"
hosts = ["reports.example"]          # allowlist: any other host yields
start = "https://reports.example/request"
capture_headings = true              # false where headings can hold secrets (some consoles print passwords)

[vars.report_id]
required = true
pattern = "^[A-Z]{2}-[0-9]{4}$"

[[state]]
id = "request"
kind = "nav"                         # nav | dismiss | consent | payment | permission | owner | secret | done
match = { path = "^/request$", controls = [{ role = "textbox" }], text = ["report number"] }
do = [{ fill = { role = "textbox", var = "report_id" } }, { click = { role = "button", name = "Continue" } }]
```

- **Controls** are addressed by `role` plus `name` (exact) or `name_re` (regex), and must resolve to exactly one visible control. Roles: `button`, `link`, `textbox`, `password`, `searchbox`, `combobox`, `checkbox`, `radio`, `menuitem`, `menuitemradio`, `option`, `tab`.
- **`text`** holds case-insensitive substrings checked inside the page. Body text never leaves the page, only a short hash of it.
- **`dialog = true`** in a `match` means that one dialog is open. Without it, the state doesn't act while a dialog is open.
- **`do`** steps: `click`, `fill` (non-secret `var` only), `press = { role = "textbox", key = "Enter" }`, `wait = 2`. A `click` or `press` must be the last step: it can change the page, and later steps would address stale controls.
- **A fresh look before every act.** Before each later step, the page must still match this one state. Each act then re-checks, in the same `run-code` call, the tab, host, path, open dialogs, owner's fields and the control's role and name; otherwise it yields. A state never acts twice on an unchanged page, in one run or across `--run`.
- **Browser permission prompts** (notifications, clipboard) are browser UI outside the page, so no fingerprint sees them. Grant or deny them once by hand per site; per-flow permissions are a later slice.

## Policy, enforced by the runner

- **Auto-acting kinds:** only `nav` (moves a form forward) and `dismiss` (banners and tours). Each flow names its own controls.
- **Owner kinds:** `consent`, `payment`, `permission` and `owner` states never act. The runner prints `OWNER: <owner_says>` and waits for the page to change, up to `--owner-timeout`. A flow file that gives one of these a `do` is refused.
- **Sign-in and card fields:** a page that shows a password field, or a login code or card field the runner knows, in any loaded frame, is the owner's too, whatever state it matches, unless that is a `secret` state.
- **Secrets never enter page code.** `secret = true` vars are refused, because `playwright-cli` echoes the code it runs. A `secret` state yields, so the agent fills it with its own clipboard helper. A state marked `secret = true` traces roles without names.
- **No snapshots and no downloads.** `run-code` writes neither. Raw `playwright-cli` output stays in memory, and only a first error line reaches stderr.
- **Tab name:** a cross-site sign-in by the owner clears `window.name`. Off the allowlist an unnamed tab is read but never acted on; only an owner wait stamps it again once it's back on an allowlisted host. An unnamed tab at home outside an owner wait, or any other name, is refused: name the tab again.

## Flows live with their repository

The skill ships the generic runner and one example flow, `flows/iana-reserved-domains.toml`, last walked live on 2026-12-29. Private flows stay in their own repositories, never here. Migrate an existing helper by writing its states, running `--dry-run` on each page, and then running it live with the owner watching.
