# jesus-house journal

notes from building the website for rccg jesus house middletown ct.

## 2026-11-06

### open graph card + clean up

swapped in a custom 1200x630 `og:image` banner matching the warm church palette so link previews look intentional instead of empty.

## 2026-10-18

### road & sanctuary scene updates

added concrete scene details across the scroll sequence: roadside directional signposts leading up to the sanctuary, a proper wooden pew + bulletin layout inside the room, and replaced the clunky Embla Sunday photo carousel with illustrated people + an open bulletin inside the sanctuary walls.

tightened portrait `x` bounds on tall phone viewports too so nothing gets cropped awkwardly at the pew edges.

## 2026-08-29

### selector fallout & closeups

renaming internal `jh-` CSS prefixes over to `app-` broke a handful of scroll-scene selectors that silently stopped animating until caught in visual review. fixed all the stray selectors and tightened a few match-cut closeups between the road and sanctuary beats.

## 2026-07-05

### galaxy a15 perf fixes (11fps -> smooth)

tested the deployed site on an actual budget Android phone (Galaxy A15) and found two big culprits dragging framerate into the mud:

- overlapping semi-transparent backdrop veils burning huge mobile fill-rate on every scroll frame
- RCF candlelight / gradient blurs doing the same double-compositing work

stripped the redundant transparent veil layers on mobile, switched heavy grain/bloom overlays to static WebP bitmaps instead of live SVG `feTurbulence` filters, and ported the wins over to `/rcf` too.

## 2026-07-04

### comeandsee stacking, dove motion & mobile traces

fixed a weird `z-index` bug inside `comeandsee` where the church card slipped behind the neighboring section frame mid-zoom, plus stopped the reduced-motion override from accidentally freezing the dove seal completely when animations are toned down softly.

chased down a phantom "60Hz stutter" in devtools that turned out to be phone power-saving mode capping the screen refresh to 60Hz anyway :)

also switched the Sunday carousel track to a 400svh 1:1 scrub and audited the CSS scroll-driven `animation-timeline: view()` setup:

- separated `.story` copy out of the scaled portal frame so text never blurs during big zooms
- replaced animated SVG `feTurbulence` grain + hidden scaled portal layers with lightweight WebP textures (jumped from 11.5fps to ~41fps on low-tier Android!)
- added `@property --zoom { inherits: false; }` because inheriting CSS custom properties down the whole DOM triggered massive style-recalc storms on scroll-up GPU rasterization

## 2026-06-27

### header contrast, veil bloom & sunday crossfade

added `data-jh-header-dark` switching so the floating header stays legible over dark candlelight/interior sections, tuned the soft bloom gradients on section veils, closed an awkward `.46-.56` scroll dead band where nothing happened for half a viewport, and smoothed the Sunday carousel into a gentle cross-dissolve.

### rcf campus fellowship (`/rcf`)

built out `/rcf` for the Wesleyan campus fellowship (Redeemed Christian Fellowship) using their real vector logo, candlelight vespers mood, and green accent kit so students find campus meetings straight off the parish site.

## 2026-06-12

### reduced-motion early return

fixed a bug in `jhScene` where the `prefers-reduced-motion` early return skipped initial visibility setup and left elements stuck invisible.

## 2026-06-11

### scroll timing & auto-deploy rule

compressed transitions across the scroll flow so every section gap hits `0.00vh` (next scene centers earlier instead of padding empty scroll distance), shortening the whole page cleanly.

also hit friction trying to get Vercel production deploys running cleanly (`vercel deploy --prod --yes` got blocked by safety prompts, plus `rm` is blocked so a tiny neutralized `__scratch_aot_check.ts` stub had to wait for manual cleanup).

### mobile pin-and-zoom port

instead of copping out to plain vertical stacking on mobile, ported the full pin-and-zoom sequence to portrait phones using `svh` units:

- gate pinned mode on `(min-height: 500px)` instead of desktop width
- measure the pinned stage's `offsetHeight` directly because `window.innerHeight` lies whenever the mobile URL bar collapses/expands
- re-center the arch exit on portrait screens where the right-hand arch would clip off-screen
- listen for orientation changes live so rotating between portrait and sideways horizontal phones switches modes cleanly without a page reload

### "what you made is mid" -> come and see walkthrough

threw out the entire v1 homepage after getting blunt feedback ("Stop, we need to redesign the site. What you made is mid."). v1 was just a neat church brochure with no real story.

rebuilt around John 1:46 ("Come and see") as one continuous zoom path where the camera travels into an element of each scene into the next (front door -> car window -> hymnal -> stained glass -> back out through the arch), driven by a shared `jhScene` directive projecting SVG `viewBox` transform origins dynamically.

first pass looked "like it's for kids" so I redrew the hand-authored SVG illustrations with way more architectural depth.

## 2026-06-10

### repo split, rccg seal & "need a ride?"

kept the Angular 22 SSR app under `jesus-house/site/` one directory below the parent workspace on purpose, because the parent folder holds 15 months of raw parish WhatsApp exports packed with member birthdays and phone numbers that should never get anywhere near git. Sanity CMS stays deferred to Phase 2 so the site ships static with nothing to rot like their old dead Wix domain.

designed five custom logos in parallel (red door, JH monogram, house-cross, steeple-light, door-dove), reviewed them all, and ended up tossing all five because using the official RCCG dove seal (`#28166F` / `#DA251D` / `#00923F` paired with Fraunces + Mulish) gives diaspora families instant recognition and skips months of parish committee sign-off.

mining the WhatsApp export (720 messages, 38 photos) surfaced two huge things:

1. the parish has zero owned web presence right now (no site, no socials, unclaimed Psalmlog listing, no URL on Google Business), so SEO needs to lock onto `"RCCG Jesus House Middletown CT"` specifically
2. the pastor writes `"Good morning, when you are ready let me know"` every Sunday morning to coordinate campus rides for Wesleyan students. instead of inventing generic church widgets, made "Need a ride?" the signature hero CTA (`mailto:` + `tel:` in v1, full campus pickup form later). doesnt need anything flashier than that right now :)
