# The mutable tag, and the cron line you cannot grep for

**2026-07-25 · open-setlist-stash · two production tenants**

## What broke

Production took an unannounced dependency upgrade, `uvicorn` 0.49 to 0.51, **25 minutes after I built an image on a machine I was not deploying from**. Nobody ran a deploy. Nobody approved anything. I found out afterward.

This one is mine end to end. No SDK bug, no upstream defect. A deployment topology I built, with a sharp edge I put there.

## The setup

Two live sites run the same codebase as two tenants, distinguished only by their `.env`:

- **Tweezer Picks**, Phish, port 3706
- **Wappy Picks**, Umphrey's McGee, port 3718

Both run the image tag `setlist-stash:0.2.0`. One tag. Both tenants. A UI change lands once and both sites get it, which is the entire point and is genuinely good.

The sharp edge is that **the tag is mutable and shared, and only one of the two directories has a build context.**

`~/docker/<app>` (Tweezer) builds the tag. `~/docker/<app>-umphreys` (Wappy) only runs it. So:

- `docker compose up -d --build` in the Tweezer directory recreates **Tweezer's** containers as a side effect. It is not a safe way to canary a change on Wappy, which is exactly what I once thought it was.
- Once the tag is rebuilt, a container that is already running stays pinned to its old image **id**. Any later `docker compose up -d` in that directory silently upgrades it, even when the person running it meant to do something completely unrelated.

That second property is the trap. The upgrade is not attached to the build. It is attached to the next unrelated thing anyone does in that directory.

## The cron line

```
0 5 * * * /home/<user>/scripts/phish-next-show.sh
```

Line 30 of that script does `docker compose up -d --force-recreate setlist-stash` in the game directory. 05:00 UTC, 01:00 ET, every night.

So any image build reaches production within hours, unattended, whether or not anyone intended to deploy.

Here is what made it hard to find. **That crontab line matches none of the words you would grep for.** Searching crontab for `setlist`, `stash`, `compose`, or `docker` returns nothing. The line is named after the thing the script was *originally* for, which is fetching the next Phish show. The deploy is a side effect buried on line 30 of a script whose name describes a different job.

I didn't find it by searching. I found it by noticing a version had changed and working backwards from the timestamp.

The script also touches the **app only, never the resolver**. So the two services in a single tenant can end up running different images, which is a second failure mode sitting inside the first.

## What I measured

There was no clever measurement here. The evidence was a timestamp correlation: an image build, then 25 minutes later a running container on a `uvicorn` version I had not chosen, at 05:00 UTC.

What I did do was enumerate every other path that could move these containers, because finding one was not evidence there was only one:

| Path | Moves the tenants? | Why |
|---|---|---|
| `phish-next-show.sh` cron, 05:00 UTC | **Yes**, app only | force-recreate on line 30 |
| Reboot / Docker daemon restart | No | `unless-stopped` restarts the same pinned image id, it does not recreate |
| Watchtower, Sundays 04:00 | No, but only by accident | runs across all ~60 containers with **no label filter**; cannot move these because the tag is local-only with no registry, so the pull fails and it skips |

The Watchtower row is the one worth staring at. It isn't currently a risk, and it isn't currently a risk **for a reason that has nothing to do with intent**. It is unfiltered across sixty containers and would happily move these the moment the image gained a registry. That is a standing sharp edge, not a control.

## What I rejected, and why

**Rejected: delete the cron line.** It does a real job. The recreate is in there because the show-data refresh needs the app to pick up new data. Removing it fixes the surprise deploy and breaks the thing the script exists for.

**Rejected: stop sharing the tag between tenants.** Two tags means two builds and the immediate reappearance of the drift I built the shared tag to prevent. The shared tag is correct. The mutability is the defect.

**Rejected, and this is the one I want on the record: fixing it right then.** The correct fix is to pin both compose files to an immutable tag, either a digest or a versioned-per-build tag, so a build stops auto-shipping. I looked at it on 2026-07-25 and deliberately deferred it to its own session rather than doing it in the middle of an unrelated task.

I am ambivalent about that call. It is defensible: changing the deploy identity of two live sites while working on something else is how you get a second incident. It's also how a known defect stays open for three weeks. What made it survivable was writing down the exact mechanism at the time, so the deferral was a decision with a description attached rather than a thing I forgot.

**Adopted immediately, because it is cheap:** tag the current image before every rebuild, `setlist-stash:rollback-<sha>`, then retag back and recreate to roll back. The host now carries `rollback-4934c93` and `pre-slugfix-20260707` from real uses of this.

That rollback convention has its own trap attached: **never run `docker image prune -a` on this host.** It destroys exactly those rollback tags, because nothing references them.

## The follow-on pass, and three more silent failures

When both tenants were later promoted onto the same pinned tag `setlist-stash:0.2.0-11da6a3`, per-tenant branding surfaced three separate ways for a favicon to look correctly wired while the browser rendered a generic globe:

**A malformed SVG fails silently.** A standalone `.svg` is parsed in strict XML mode. The Wappy mark had `--` inside an XML comment, because the CSS custom properties were written as `--gold`, and XML forbids `--` inside comments. The file never rendered. It still served HTTP 200 with the correct content type. There is no error anywhere. `open-setlist-stash` now XML-parses every shipped `.svg` in CI.

**Setting nothing means serving the platform placeholder.** Tweezer had its real artwork sitting inside the image for weeks while its `.env` set no `FAVICON_*` variables, so it served the neutral demo mark. Adding art to the repo does nothing on its own. `OG_IMAGE` was unset on both tenants, so every share of the Umphrey's site unfurled with the Phish demo's social card.

**The CDN holds what it has already served.** Cloudflare keeps a 4 hour TTL on every URL it has served, and I had no purge token. Fixing a broken file in place leaves the broken copy live at the edge. Deploying under a filename the edge has never seen is a guaranteed MISS and goes live instantly. That's a workaround, not a fix, but it's the one that works at 11pm.

One more, because it cost real time: `wappy-poster.css` references a display font everywhere and **never loads it.** No `@font-face`, no `@import`, and the page's only Google Fonts link is for a different family. Reading the stylesheet suggests one rendering; the live site shows another. Check that a font is actually loaded before concluding anything from CSS.

## The verification blind spot

Two of them, both of the same shape: a green check that does not mean what it looks like.

- The database-backed tests need a DSN that only exists in CI, so **local gates passing means less than it appears to**.
- **`trivy fs` does not detect vulnerable Python packages the way `trivy image` does.** An `fs` scan passed clean against a `starlette` version carrying two HIGH CVEs. Scan the built image, not the source tree.

## What changed

- The mechanism is written down, including the crontab line that no search finds.
- Rollback tagging before every rebuild, and a standing prohibition on `image prune -a` on this host.
- Both tenants pinned to the same explicit build tag, `0.2.0-11da6a3`, ending a period where one had been on a stale variant.
- CI XML-parses shipped SVGs.
- Image scanning replaced filesystem scanning.

## Reversal condition

The immutable-tag fix is still the right one and is still open. When it lands, the rollback-tagging convention becomes redundant for these two services and should be removed rather than carried, because a convention that no longer does anything is a thing people keep obeying for no reason.

The one I would not reverse: the cron line stays where it is, but any script that recreates a container should say so in its own name. `phish-next-show.sh` does two jobs and is named after one.
