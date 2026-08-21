# The read-only mode that wasn't

**2026-08-12 · mcp-unifi v0.21.0**

## What broke

Nothing broke. This one never shipped, which is the only reason it's worth writing down.

`mcp-unifi` is an MCP server that gives an LLM agent tools against a live UniFi controller: my actual home network, my actual firewall rules, my actual VLANs. 134 tools. The agent can create a VLAN, open a port forward, or delete a WLAN.

I wanted a read-only mode. `MCP_UNIFI_READONLY=true` should hide every mutating tool from `tools/list` and refuse it on `tools/call`, so I could hand the server to something I trusted less and know it could only look.

My own written scope for that feature said: gate on the tool-name prefix. Block `create_`, `update_`, `delete_`, `set_`, `provision_`, `apply_`, and `reboot`. Everything else is a read.

That's a completely reasonable-looking rule. It's also wrong, and it would have shipped a read-only mode that deletes things.

## What I measured

Not a benchmark. An enumeration, which is the only measurement this needed.

I listed all 134 tools and classified each one by hand against the prefix rule. The split is 62 mutating, 72 read-only. **Thirteen tools match none of the seven prefixes. Twelve of those thirteen mutate.**

```
restore_config          block_client         unblock_client
quarantine_client       reconnect_client     restart_device
rename_device           toggle_traffic_rule  toggle_traffic_route
locate_device           trigger_speedtest    confirm_destructive_action
```

Read that list as an attacker would. `restore_config` overwrites the entire controller configuration. `block_client` kicks a device off the network. `restart_device` reboots the gateway.

And then there is the last one. `confirm_destructive_action` is the second half of my own preview-then-commit handshake. It **executes a queued deletion**. Under a prefix gate, an agent in "read-only" mode could not call `delete_vlan`, but it could call `confirm_destructive_action` and commit a deletion that had already been queued.

A read-only mode that permits the commit step of a delete is worse than no read-only mode at all, because no read-only mode doesn't lie to you.

## Why the rule was wrong, generally

The prefix gate fails for the same reason a secret-redaction pattern list fails, and I had just been bitten by that one a week earlier. Both are **allowlists dressed as denylists**. You write a rule that names the things you thought of, the rule runs clean, and the diff reads as coverage. The failure is silent and invisible in code review, because the code that is missing does not appear in a diff.

The tell in both cases is the same: the rule is derived from the *name* of a thing rather than from a *property* of the thing. Names are written by humans in a hurry. `toggle_traffic_rule` is a mutation that happens to be named after a verb I did not put on my list. There's no amount of care in writing the prefix list that makes the approach sound, because the next tool I add will also be named by me in a hurry.

## What I rejected, and why

**Rejected: a longer prefix list.** This was the tempting fix, and it is the wrong shape. Adding `restore_`, `block_`, `toggle_`, `restart_`, `rename_`, `quarantine_`, `reconnect_`, `locate_`, `trigger_`, and `confirm_` gets the count to zero *today*. It fails silently the first time I add a tool named something I have not thought of yet, and it fails in the direction of permitting a write. A control that degrades toward open is not a control.

**Rejected: an explicit denylist of the 62 mutating tools.** Same failure, one step removed. A new mutating tool is absent from the list by default, so the default is "read", so the default is "allowed".

**Rejected: inferring mutation from the HTTP verb the tool eventually issues.** Attractive because it is a real property rather than a name. It does not hold: several read tools issue `POST` because the controller's API takes query bodies on `POST`, and the composite tools issue several calls of mixed verbs. The property is real but it is not the property I care about.

**Chosen: make classification a required argument, and fail to start without it.**

`mutates: bool` is now a **required keyword-only argument** on the `@audited()` decorator that every tool already carried. Omitting it is a `TypeError` at import time. The server does not start. There is no path where a tool exists and its mutation status is unknown, because the process cannot reach a serving state in that condition.

Three layers, all fail-closed:

1. The required keyword argument, enforced by Python at import.
2. `UnclassifiedToolError` from `register_modules`, which catches anything that gets past the decorator.
3. A test that enumerates live tool registration and asserts every registered tool carries a classification.

`WriteGateMiddleware` sits beside the existing `ScopeMiddleware`, installed last so that it is innermost, which means refusals exit through the normal error envelope rather than as a framework exception.

The important property is not that the new rule is more accurate. It is that the new rule **cannot be silently incomplete**. The old design's failure mode was a wrong answer. The new design's failure mode is a server that will not boot. I would rather be woken up than lied to.

## Two decisions inside the decision

**Refusals are audited under their own field, not folded into the error.** A refused call writes `denied_by` with a value of `"readonly"`, `"scope"`, or `null`. I did not reuse the existing `error` string, because `success: false` already means three different things: the tool raised, the controller returned an error, or the call was never made at all. Only the third is a security event, and only the third is what an operator wants to review. Keeping it in its own field makes the whole query `jq 'select(.denied_by)'` instead of a regex over prose.

**The refusal message the client sees is deliberately vaguer than the one the audit log records.** A scoped client that gets told precisely which control blocked it can enumerate the module layout by probing tool names until the message changes. So the client gets a flat refusal and the audit record names the control. The operator is entitled to detail the caller is not.

## The one that would have been embarrassing

`mcp-unifi` ships a replay tool, `mcp-unifi-replay`, that reads the JSONL audit log and re-executes what it finds. Useful for reproducing a sequence against a stub controller.

If replay had processed `denied_by` records like any other line, then replaying a log containing a **refused** `delete_vlan` would have **performed the deletion that policy blocked**. The audit log would have become a mechanism for laundering a denial: get refused, then ask the replay tool to do it for you.

`mcp-unifi-replay` skips `denied_by` events. If you are building an audit log and a replay tool over the same records, the refusals have to be inert in replay, and that is not obvious until you say it out loud.

## Accepted limitation

Refusal records have no deduplication and no rate limit, so a hostile client can pad `audit.jsonl` by hammering a blocked tool. This is fine on a LAN where every permitted call already writes a line and the disk budget is the same either way. It would need revisiting if the server were ever exposed beyond one. Writing it down here so that "we thought about it" is checkable rather than assumed.

## Reversal condition

I would drop the required-argument approach if the tool surface ever became large enough that classifying by hand stopped being tractable, say low thousands. At that point the right move is a capability declaration attached to each backend call rather than to each tool, so classification is derived once at the layer that actually performs the write. At 134 tools, hand classification with a fail-closed gate is cheaper and more auditable than the abstraction that would replace it.

I would **not** reverse it for the reason that will actually come up, which is that adding a tool now requires an extra argument and that is mildly annoying. That annoyance is the control working.
