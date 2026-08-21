# Redaction fails two ways, and only one shows in a diff

**2026-08-12 · mcp-unifi v0.20.0 · GHSA-m3mv-27vr-gh2w**

## What broke

`mcp-unifi` returns UniFi controller records to an LLM. Controller records carry secrets: WiFi passphrases, IPSec pre-shared keys, RADIUS secrets, API keys. Those records go into a model's context, into a transcript, and sometimes into a pasted bug report.

The module docstring said read paths were redacted by default. They weren't. `redact()` was wired into exactly two modules out of the set, `wlans` and `dynamic_dns`, and the docstring had been claiming full coverage for the module's entire existence.

That's bad, but it's the *boring* half of the bug, because it is greppable. The interesting half is the one you can't see.

The finding came in from outside. An external fork, `adibirzu/mcp-unifi`, had hardened the server for its own multi-site network and never opened a PR. I found it, read the diff, and two of its three findings were real.

## The two failure modes

**1. Wiring gap. Visible.** The emitter never calls `redact()`. This shows up as a missing import or a missing call. You can grep for it. Code review catches it. It's a normal bug.

**2. Pattern gap. Invisible.** The emitter *does* call `redact()`, on a record whose secret field matches nothing in the pattern list. The call is a silent no-op. It changes zero bytes of output. In the diff it reads as coverage. In review it reads as fixed. Every test you would casually write passes.

This is the same silent-no-op class as classifying tools by name prefix: a rule that names the things you thought of, running clean over the things you did not.

## What I measured

Not a benchmark, an enumeration again, and this time a mechanical one.

The specific case that made it concrete: UniFi device records carry `x_authkey` and `x_vwirekey`. Neither matches anything in the old pattern list. So wrapping `list_devices` in `redact()`, which is exactly what the obvious fix would have been, would have **changed zero bytes of output while looking fixed**.

Substring matching turned out to cut in both directions, and every one of these was a real miss:

| Pattern | Field it does not catch | Why |
|---|---|---|
| `psk` | `x_ipsec_pre_shared_key`, `x_preshared_key` | no literal "psk" in either |
| `password` | `passwd` | truncated spelling |
| `api_key` | `X-API-Key` | header spelling, and the docstring had wrongly claimed this one for the module's entire life |

So I stopped doing it by eye. The sweep is now mechanical: **AST-enumerate every literal dict key in `src/`, then ask which credential-shaped ones the predicate misses.** That is the only version of this that scales, because the human version is exactly the process that produced the gap.

## What I rejected, and why

The temptation once you have been burned is to widen the patterns. Each of these was proposed and each is wrong:

| Rejected pattern | What it eats |
|---|---|
| `key` | `public_key`, which a caller legitimately needs |
| `auth` | `auth_required`, a boolean |
| `pin` | substring-matches through `mapping` |
| `code` | `status_code` |

Each rejected pattern is now pinned by a **negative test sitting next to the near-miss that rejected it**, so the next person who thinks "why don't we just match `key`" gets a red test and a reason instead of rediscovering it.

That produced the rule I would keep: **add a pattern only when it names a value, never a reference.** `radiusprofile_id`, `public_key`, `status_code`, `auth_required`, and `pin_length` are all references to a secret or properties of one. None of them is a secret. A predicate that cannot tell those apart is not a redaction predicate, it is a field deleter.

I also rejected one of the fork's three findings. It flipped `verify_ssl` from `False` to `True` by default. Correct for its author's environment, wrong for the default here: this server's primary target is a self-signed home gateway, and a `True` default means the out-of-box experience is a TLS error. The default is deliberate and documented. I took the two findings that were right, credited Adrian Birzu by name in the CHANGELOG and the module docstring, and said why I was not taking the third.

## The test discipline this actually turns on

This is the part I would carry to any other project.

**A redaction test must be verified red for the right reason, twice, one per half.**

1. Revert the **pattern** and confirm the test fails.
2. Separately, revert the **wiring** and confirm the test fails.

A test that would still pass with either half reverted is not testing what it claims. It's testing that the function returns a dict.

Two more that fall out of the same reasoning:

**Assert both directions in every test.** The secret becomes the sentinel *and* the neighboring non-secret fields survive unchanged. Without the second assertion, a future change that drops fields entirely instead of redacting them passes every test you have.

**A fixed key allowlist is not a reason to skip `redact()`.** The argument "this tool projects to a fixed set of keys, so secrets cannot get through" is true right up until someone adds a key to the projection. And as written it is untestable, which is worse: the claim passes vacuously because there is no way to exercise the failure. The fix is to extract the projection so a test can monkeypatch it to a passthrough and prove that `redact()` is what is holding the line.

## The path nobody thinks about

**Write paths emit too.** This is where I had the largest gap, and it is structurally the worst place to have one.

- A `dry_run` preview echoes the caller's payload back. The caller just typed the passphrase. The preview returns it.
- A create returns the controller's echo of the object it created, which includes the secret.
- `composites.py` had three emission points per tool.

The worst of the three is the `partial` record emitted on rollback. It fires **when something has already gone wrong**, which is precisely the moment when a human copies the output into an issue or a chat message to ask for help. The output most likely to be pasted in public was the one least likely to be redacted.

## What changed

- `redact()` covers read and write paths, including previews, creates, and rollback records.
- Pattern list rebuilt from the AST sweep rather than from memory. Every spelling the controller actually uses is written out literally.
- Rejected patterns pinned with negative tests.
- `restore_config` now force-disables restored **networks** carrying the redaction sentinel, matching behavior WLANs already had. A backup taken from a controller with VPN networks now restores those networks `enabled=false` rather than round-tripping a cleartext PSK back onto the wire. That behavior change is why this was a minor version bump and not a patch.
- Suite went 1,012 to 1,046 tests. 34 new, all of them for this.
- **GHSA-m3mv-27vr-gh2w** published for the pre-0.20.0 credential disclosure. Medium, CWE-200 and CWE-532, affecting `< 0.20.0`.

## Two things I could not verify, stated as such

**The field spellings `x_authkey` and `x_vwirekey` are not confirmed against my live controller.** Reading them through the deployed container would have dumped those exact secrets into a transcript, via the precise defect I was fixing. The tests use synthetic records. If the live spelling differs, the fix misses.

**The advisory does not notify anyone.** `mcp-unifi` is not on PyPI, so the GHSA carries an `ecosystem: other` row and generates no Dependabot alerts. Its value is the Security tab and the GitHub Advisory Database being searchable. It is a public record, not a notification channel, and publishing it does not mean downstream users were told.

## Left open deliberately

`card_id` on the Access module identifies a physical access card. It is already inside a redacting path. Whether it counts as a secret depends on whether you think a card identifier is a credential or a reference to one. By my own rule above it is a reference, so it stays. Noting it because "we did not think about it" and "we thought about it and left it" should not look the same from outside.

## Reversal condition

The pattern-list approach survives only while the field surface is enumerable. If the controller ever returns free-form user-defined fields, matching on names stops being sound at all and the answer becomes an allowlist projection at the client boundary, with everything not explicitly requested dropped. That is a much larger change and a worse developer experience, so it waits until the enumeration stops holding.
