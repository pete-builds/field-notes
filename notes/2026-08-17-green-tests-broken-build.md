# Green tests, broken build, and a screenshot that lied

**2026-08-17 · Dewfront**

## What broke

I removed a prop from a component. The test suite passed. I took a verification screenshot and the old UI was still there.

The obvious conclusion is that my change regressed something. That conclusion is wrong, and it's wrong in a way that would have sent me looking for a bug that did not exist.

The truth was that **the build never produced a new bundle at all**, and the preview server was still serving the previous one. I was looking at a screenshot of code from before my change and interpreting it as the result of my change.

## The mechanism

Three things had to line up, and all three are default behavior:

1. **`vitest` type-checks nothing by default.** Removing the prop left three test files still passing it. Vitest tolerates an extra prop, so the suite went green.
2. **`tsc -b` rejects it.** So `npm run build` failed.
3. **A static preview server has no idea its `dist/` is stale.** It served the last successful build, happily, with a 200.

So: `npm run test` green, `npm run build` red, preview server serving a bundle from before the change, and a screenshot that shows the old UI.

Every individual behavior is correct. The combination produces a confident, specific, wrong answer.

## What I measured, and the control I was missing

The measurement that resolves this is embarrassingly small, and the reason I did not have it is that I never thought I needed it.

**The served asset hash.**

A built bundle is emitted under a content-hashed filename. If the hash the live host is serving matches the one that was there *before* the build, the build did not land, regardless of what any test said and regardless of what the page looks like. If it matches the one the build just emitted, then whatever you are looking at is genuinely your code.

That is the positive control. Without it, "the page looks unchanged" has two indistinguishable causes:

| Observation | Cause A | Cause B |
|---|---|---|
| Page shows old UI | my change had no visible effect | my change was never built |

The screenshot cannot separate them. The asset hash separates them in one line.

The second control, which is even cheaper: **check that the build exited zero.** I had run the build as part of a chain and not looked at its exit code, because the test output above it was green and green is what the eye stops on.

## What I rejected

**Rejected: the regression hypothesis.** This is the whole note. The first explanation was "my change broke the render", and it was a plausible, specific, checkable hypothesis. It was also going to cost an hour of looking at component code that was fine.

What killed it was not cleverness, it was ordering. Before debugging the render I checked whether the render had ever run. It had not.

**Rejected: adding type-checking to the test command as the fix.** Tempting, and I did want `tsc` in the loop, but making `npm run test` slower and heavier is not the lesson here. Tests being permissive about types is a reasonable design choice by vitest, and a project that leans on it for speed is not misconfigured. The failure was that I treated a green suite as evidence of a property it never claimed to check.

The narrower and more durable fix is to stop treating "tests pass" as "code compiles", because they are separate claims and only one of them was being made.

## The generalized version

> A green test suite is not evidence that the project compiles. A rendered page is not evidence that your code is running.

Both of those are statements about **what a signal actually attests to**, versus what we let it stand in for. The pattern shows up everywhere once you look:

- `docker ps` says `healthy` on a container that is leaking a transport session on every health probe. The health check attests that a route returned 200. It doesn't attest that the process is well.
- `trivy fs` passes clean on a source tree whose built image carries two HIGH CVEs. The filesystem scan attests to what is in the repo, not what is in the image.
- A redaction function that is called but matches no pattern attests that the call happened, not that anything was redacted.

Each of these is a signal doing exactly its job, being read as a broader guarantee than it makes.

## The corollary that matters most to how I work

I direct agents to do most of the implementation. This is the failure mode that makes that dangerous, and it is not the one people usually worry about.

**An agent can honestly report "no regression found" while looking at a stale page.** It isn't hallucinating. It isn't being careless. It looked at the page, the page was fine, and it told me the truth about what it saw. The observation was correct and the conclusion was wrong, because the thing being observed was not the thing we both believed it was.

You can't fix that by telling the agent to be more careful, and you can't fix it by reading its output more skeptically, because its output is accurate. You fix it by changing what counts as evidence. "Verify the asset hash, not the pixels" is a rule an agent can follow exactly, and following it exactly produces the right answer.

## What changed

- Never conclude "regression" from a screenshot. Confirm the build exited zero **and** that the served asset hash changed, before interpreting any visual result.
- On a deploy, compare the bundle filename the live host is serving against the one the local build just emitted. Matching the old one means the build did not land.
- Run `npm run build`, not just `npm run test`, before believing any UI verification.
- Verification instructions for agents name the asset hash as the check, not the appearance of the page.

## Reversal condition

If the build gains a type-check gate that fails the test command too, then a green suite would genuinely imply a compile and the first rule could relax. The asset-hash check would still stay, because it covers a different failure: a build that succeeded but never reached the host. Those are two claims and they need two checks, which is the same mistake as the original one, one level up.
