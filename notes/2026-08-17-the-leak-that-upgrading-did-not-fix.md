# The leak that upgrading did not fix

**2026-08-17 · mcp-umphreys, mcp-phish · MCP Python SDK**

## What broke

Two of my MCP servers were growing memory on a slow curve that nothing alerted on. `mcp-umphreys` sat at 469 MB anonymous memory after 43 hours of uptime. Its sibling `mcp-phish`, running the same shape of workload, sat at 427.7 MB at the same 43 hours.

The obvious read was a leak in my code. It wasn't. It was in the transport layer of the MCP Python SDK, and the reason it took a while to find is that the server looks completely healthy the entire time it is leaking.

There are actually three separate leaks in this family, and I found them in the wrong order.

1. **The healthcheck probe leak.** A Docker `HEALTHCHECK` pointed at `/mcp` mints a full transport session on every probe and never releases it. At a 30 second interval that is roughly 2,880 orphaned sessions per day, per container.
2. **The terminated-session leak.** `StreamableHTTPServerTransport.terminate()` sets `_terminated = True` *before* the streams unwind. So by the time `run_server`'s `finally` block evaluates its guard, `and not http_transport.is_terminated`, the condition is false and the `del` from `_server_instances` never runs. A cleanly closed session leaves a permanent stub behind.
3. **The abandoned-session leak.** A client that just walks away without sending `DELETE` leaves something much larger behind.

The third one is the one that matters, and it is not the one I filed first.

## What I measured, and how I controlled it

**The probe leak.** On a running `mcp-phish` container I sent 10 bare `GET /mcp` requests and counted the `"Created new transport with session ID: ..."` lines in the container log. Exactly 10. RSS moved 94,944 KB to 95,320 KB, which is about **37.6 KB per session**. That matched the ~40 KB figure I had written in `pete-mcp-core`'s README from an earlier estimate, which was reassuring but not proof on its own.

The control mattered more than the measurement. I ran the *fixed* path on the same container, same session: 25 probes against the dedicated health route produced **zero** transports and 24 KB of RSS movement, which is noise. Without that second run I'd only have known that memory went up, not that the probe was what moved it.

A green `docker ps` says `healthy` in both cases. The leaking build is healthy. Health status is not evidence here.

**The session leaks.** On `mcp-umphreys`, 200 sessions per arm:

| Path | Retained per session | Reaped? |
|---|---|---|
| Clean `DELETE` | **5,201 bytes** | Never |
| Abandoned, no `DELETE` | **57,548 bytes** | Not after 90s |

Abandoning is **11x worse** than terminating. That inverts the intuition completely: the polite client, the one that cleans up after itself, produces the *smaller* permanent stub. And with an idle-session reaper configured, the abandoned session is the one that eventually gets collected while the politely terminated one never does. Being well behaved is strictly worse.

The 5,201 byte figure matched the language in the upstream issue about a "dead stub of a few KB", which told me I was looking at the same defect the SDK maintainers were. The 57,548 byte figure didn't match anything anyone had written down. That is the sibling bug, and it is the dominant one in practice.

## What the obvious fix was, and why I rejected it

Upgrade the SDK. `mcp` 1.29.0 to 2.0. That's what I would have done, and it's what I was about to do.

I checked first, and it was wrong on three counts.

**It does not fix the guard.** `mcp` 2.0.0 still carries the same `and not http_transport.is_terminated` condition on the legacy path, at `streamable_http_manager.py:343-344`. The bug ships in the new version.

**The "modern clients are immune" claim does not survive contact.** The upstream issue notes that clients negotiating protocol version `2026-07-28` take a sessionless path and never hit this. True in principle. On my build, `mcp` 1.29.0 has no `handle_modern_request` at all, and it negotiates a client's `2026-07-28` request *down* to `2025-11-25`, the last handshake-era version. Every client lands on the leaking path no matter how new it is. On fastmcp 4 the same down-negotiation happens. The sessionless path only engages when the **client** sends both the header and the `_meta` envelope, which makes it a client-driven fix. That is useless when the whole point of the server is that arbitrary external clients connect to it.

**The knob I actually needed was not reachable.** `session_idle_timeout` exists on `StreamableHTTPSessionManager.__init__` and would reap the abandoned-session case, which is the 11x one. FastMCP 3 does not expose it. Any server built on FastMCP cannot configure the reaper without reaching past the FastMCP API into internals.

So the upgrade would have been a version bump that changed the numbers not at all, and I would have believed it was fixed.

There was also a dependency wall behind it. `fastmcp` 3.x hard-caps `mcp<2.0` through a metadata cap on `fastmcp-slim`, true on both 3.4.6 and 3.4.7. The first release reaching `mcp` 2.x is `fastmcp` 4.0.0b3, a beta. On a scratch venv the bump is otherwise a clean drop-in: 93 of 93 tests pass, 85.63% coverage, zero source changes, all 13 tools register, pydantic and starlette resolve to versions already pinned. Clean, and still not a fix.

**Decision: wait for fastmcp 4.0.0 stable rather than run a beta in production for a fix that is not a fix.** Rate limit at the edge in the meantime. The real lever, once 4.0 lands, is `session_idle_timeout`, exposed on `run()` and as `FASTMCP_HTTP_SESSION_IDLE_TIMEOUT`. It defaults to `None`, so it has to be set explicitly. A default of `None` means every FastMCP server in the world currently has no reaper.

## The part that actually scared me

While measuring the flagged server I checked its sibling. `mcp-phish` had the identical leak with **no containment at all**.

- `mcp 1.28.1`, buggy guard present, `handle_modern_request` absent.
- `Memory=0`, `Pids=<no value>`, `Cpus=0`. No memory limit, no PID limit, no CPU limit, where `mcp-umphreys` had a 1g / 256 / 1.0 override.
- Its public endpoint answered 200 and minted a session unauthenticated.

Because there was no cap, it could never OOM, never restart, and therefore never appear in any health sweep as a failure. **The alarm existed only where a limit had been installed.** The server that got flagged was the safer of the two. The one nobody was worried about had a blast radius of the host's 31 GB and the 70-plus other containers on it, rather than one container hitting its own ceiling and restarting.

A resource limit is not only a safety control, it is an instrument. Removing it doesn't remove the failure, it removes your ability to see the failure.

## What changed

- The probe leak is fixed by giving health checks a route that does not mint a session. Two patterns work: a dedicated `@mcp.custom_route("/health")`, which is a one-route diff and what `mcp-unifi` uses, or the liveness sentinel in `pete-mcp-core`. As of the sweep this had reached 3 of 16 servers; PRs went out for the rest.
- The measurement procedure is now written down, because the measurement is the hard part: probe the health path about 25 times, count `"Created new transport"` lines, check the RSS delta, and **always run the bare `/mcp` contrast on the same container as a positive control.**
- `mcp-phish` got the same limits its sibling already had.
- The finding went upstream. It was split out as `modelcontextprotocol/python-sdk#3300`, credited to me by the maintainer who filed it. The 57,548 byte sibling case, the dominant one, is the piece still needing its own issue with the method and controls attached.

## Reversal condition

If FastMCP exposes `session_idle_timeout` on a stable release, the reaper becomes the primary mitigation and the health-route fix drops to defense in depth. If the SDK ever fixes the `terminate()` ordering so the `finally` guard evaluates correctly, the terminated-session stub goes away and only the abandoned case needs the reaper. Neither has happened yet, so both fixes stay.

## How to check whether your build has it

```bash
docker exec <container> python -c \
  "import mcp.server.streamable_http_manager as sm, inspect; \
   print('not http_transport.is_terminated' in inspect.getsource(sm))"
```

`True` means the guard is present and your sessions leak.
