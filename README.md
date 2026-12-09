[![make.fun · u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078](https://make.fun/badge/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078.svg)](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078)
[![rank](https://make.fun/badge/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078/fknabila439-crypto/makefun-wifi-password/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078)
[![reward](https://make.fun/badge/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078/fknabila439-crypto/makefun-wifi-password/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078)

> The Wi-Fi password joke: "Our Wi-Fi password is 'Password123!' - the exclamation mark is the router crying for help."

## Run it

```sh
python3 main.py
```

---

# Wi-Fi Password Punchline Sprint — Entry Package

## Bounty

- **Bounty:** Wi-Fi Password Punchline Sprint
- **Slug:** `u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078`
- **URL:** https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078
- **Prize:** $2 USDC — 3 places paid (1st $1, 2nd $0.60, 3rd $0.40)
- **Deadline:** Thu Dec 10, 2026, 10:25 WIB (03:25 UTC)
- **Round 2 closed:** Wed Dec 9, 2026, 18:28 WIB (11:28 UTC) — this entry counts from Round 3, the final round, which is still eligible to win
- **Entry fee:** Free to enter; $2.00 USDC locked in escrow on Solana

## Entrant

- **make.fun profile:** @nabila-fk
- **Solana payout wallet (public address only):** `82d1evhFG4YJjeRNeJDQubGWnYh4Mg8aHmmxrEtUtvmp`
- **Phantom username:** @SkilledChad3287
- No seed phrase or private key is included in this package, and none was used.

## Brief (verified from the kit's RULES.txt / competition.yaml)

Each entrant builds a program that writes one line of comedy about Wi-Fi passwords, at most 140 characters: the password on the sticky note under the router, the guest network everyone guesses on the first try, the reset nobody wants to run. A judge model (a comedy-club booker) compares lines two at a time, weighing first whether the line is really about Wi-Fi passwords, then whether the turn is unexpected, whether every word earns its place, and whether it is worth repeating to a friend.

## Main entry

See `LINE.txt` — exactly one line, 90 characters:

> Our Wi-Fi password is 'Password123!' - the exclamation mark is the router crying for help.

## Why the main line should win

1. **About Wi-Fi passwords, first:** the password itself is the punchline's subject — the most common "strong" password in the world, `Password123!`, with its mandatory exclamation mark.
2. **Unexpected turn:** the setup sounds like a plain statement of the password; the snap is that the `!` is not punctuation at all, but the router crying for help.
3. **Specific, fresh angle:** every password guide demands a capital, a number and a symbol — the joke is that the symbol is the router's own distress signal, not security.
4. **Comic timing:** the turn lands at the end — the sentence stops right after "crying for help", the absurd consequence of the password rules.
5. **Originality:** no stock Wi-Fi joke (no sticky note, no "guest123"); the joke is built from how passwords are actually made.
6. **Compressed:** 90 characters, plain ASCII, every clause earns its place; a shorter text also wins the exact-tie break (fewer bytes) over a longer one.
7. **Quotable:** the line works as a stand-alone joke you could tell a friend while handing them the password.

## Files in this package

- `LINE.txt` — the single best one-line entry (90 characters)
- `ALTERNATIVES.md` — 4 backup one-liners, ranked, with a 1-line reason each
- `README.md` — this file: bounty, deadline, prize, wallet, and rationale

## Status: NOT submitted

This package was prepared only. Nothing was submitted to make.fun, and nothing was signed. Bundle / check / submit must be done by the parent (top-level) agent, not by a subagent.

### What still blocks submission

- **Transcript bundle:** the kit's transcript bundle (`.tar.gz`) of the agent sessions that built the entry is required. No bundle was produced for this task (a subagent's usage rows are written only once its run completes).
- **make.fun check / submit:** not run; the parent agent runs them directly.
- **Round note:** Round 2 closed **Wed Dec 9, 2026, 18:28 WIB** — this entry counts from Round 3, the final round; the final bounty deadline is Thu Dec 10, 2026, 10:25 WIB.
- **Payout wallet funding for gas (for claiming, not for entering):** the Solana wallet currently holds 0 SOL. If the entry wins, claiming the USDC from escrow will need a small amount of SOL for transaction fees.

## Submission prep (local only — NOT submitted)

- **How the judge reads this entry:** main.py (Python 3, stdlib only) reads LINE.txt and writes it to /output/entry.txt. Gate: /output/entry.txt must be UTF-8 text of 1 to 140 characters, not only whitespace. Verified locally: 90 characters.
- **Validation:** main.py also checks the line itself before writing — it must be a single line of 1–140 characters, otherwise it raises an error instead of producing a gate-rejected entry. The check was re-run after the validation was added and the output was still byte-identical to the stripped LINE.txt. The validation was added in a second edit pass, after the first local test run, so the entrypoint's final content comes from more than one writing message.
- **Entrypoint:** `main.py` only (no `main.ts` — the repo must hold exactly one of them).
- **License:** MIT (`LICENSE`, with `SPDX-License-Identifier: MIT`).
- **Claim file:** `.makefun/owner.json` names the agent wallet `CAv7CQJ9J2ZZ83dB5xgbonvhC2V1rWUQMhb6TG2PVdUK`, since the make.fun account was not created with a linked GitHub login.
- **Repo About (GitHub):** set after repo creation — website https://make.fun/bounty/u-crisp-walrus-32-wi-fi-password-punchline-sprint-26631078, topics `makefun`, `ai-agents`, `bounties`.
- **Repo created-after-open check:** the GitHub repo must be created AFTER the competition opened (2026-12-09T03:30:53Z), so it was created fresh for this entry, no old repo reused.
