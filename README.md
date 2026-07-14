# FRB Preflight — Live Demo (Warren / Peltz call)

Single self-contained file: **`frb-preflight-demo.html`**. No build step, no external
dependencies — open it over `http(s)://` (not `file://`, see CORS below).

Implements SPEC §5. Ships in **`scripted`** mode with an **empty API key** so it is safe
to open anywhere and the `SIMULATION` badge cannot come off by accident.

## Going live (in order)

1. **Zonu gate first (SPEC §2).** `makeRules` (6 rules) → record `policy_id`.
   `runPolicyTests` on the six §3 action strings → iterate to **6/6 `passed`**.
   Save that run as the confirmation artifact. Do not flip to live before this passes.
2. Edit the `CONFIG` block at the top of the `<script>`:
   - `POLICY_ID` = the compiled policy id
   - `API_KEY` = a low-credit / rotatable key (**never commit it**)
   - `MODE` = `"live"` → badge becomes `LIVE · api.icme.io`
3. Rehearse all six scenarios twice; confirm verdicts match the §3 table.

## Config flags

| Flag | Default | Purpose |
|---|---|---|
| `MODE` | `scripted` | `live` wires to the API; `scripted` runs fully offline (fallback / MP4-equivalent). |
| `USE_JSON_FALLBACK` | `false` | `true` → `POST /checkItProd` (single JSON) instead of SSE `checkIt`. Flip if SSE is flaky on the call network. |
| `ENABLE_CUSTOM_ACTION` | `false` | SPEC §5.6 stretch free-text input. Enable only after adversarial rehearsal. Unparseable actions **fail closed** (UNSAT). |
| `PROOF_POLL_INTERVAL_MS` / `PROOF_POLL_TIMEOUT_MS` | 5s / 120s | `GET /proof/{id}` polling until the proof is ready (proofs lag 30–60s+). |

## Behavior

- SSE `1/3 → 2/3 → 3/3 → done` events drive the existing step animation 1:1; `done`
  populates verdict (`result`), reason (`detail`), extracted values (`extracted`), and the
  receipt (`check_id`, `result`, `verification_time_ms`, `zk_proof_id` — no invented rows).
- **Verify panel** (SPEC §5.4): `Verify this receipt` POSTs to public `verifyProof` (no API
  key), renders the JSON, and handles **409 "proof used"** (single-use). `Show curl` prints the
  exact command; `Copy proof_id` lets FRB verify from their own machine.
- **Fallback (SPEC §5.5):** any error/network failure shows the banner
  *"Live API unreachable — showing recorded run"* and falls back to that scenario's canned
  verdict. Never a blank panel.

## Operational gates NOT handled by the page (owner: Zonu / Houman)

These require the live API + real credits and must be done outside this file:

- [ ] `makeRules` compiled, `policy_id` recorded
- [ ] `runPolicyTests` 6/6 `passed` — confirmation artifact saved (**badge gate**)
- [ ] **Confirm UNSAT results produce a verifiable `zk_proof_id`** — scenarios C and A are
      both UNSAT and the verify moment (§6.4) depends on it. Validate before the call.
- [ ] **CORS confirmed** for the page's origin against `api.icme.io` on the call network.
      `file://` origin is `null` and typically blocked — serve over http(s).
- [ ] Credits topped up + second API key as spare (325 − 300 makeRules leaves only 25 checks;
      rehearsals + inventory will exceed that). Top-up is required, not optional.
- [ ] ≥3 never-verified `proof_id`s banked in a text file — **verify none of them before the call.**
- [ ] Network-kill fallback tested once; MP4 open in a background tab.
- [ ] Wyatt briefed on the spec + run of show.
