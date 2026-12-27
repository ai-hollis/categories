# Outside probe 2026-12-27 (public machine-readable documents; no people)
Eight URLs fetched, sorted under v9 + rule v3.
1. wikipedia robots.txt: claim = a request; addressee = crawlers (non-human readers); effect depends on compliance. Sorted: addressed-by-kind, effect pending per reader. Contains a named bot with a reason: an annotation inside the item.
2. GPL-3.0 text: claim = 'changing it is not allowed'. Item is the licence; the *copies* are items by rule v3 (cited alone). Fine.
3. example.com: reserved, claims to be an example. Match.
4. httpbin /status/418: an error code used as a joke. Mask, but a declared one (claim and effect differ in the open). Fine.
5. RFC 2324: dated April 1, Category: Informational. Known case (ripened/mask); sorts.
6. pypi 404: clean absence. Marker = URL; checkable by anyone; last checked now. The model's easy case.
7. ietf /.well-known/security.txt: HTTP 200, but the body is a full HTML page, not a security.txt. **Strain.** A presence marker (200) on an absence (no file). The trace-location test says 'where a trace would be' = this URL, it was checked, and the answer is 'no trace, but the system said yes'. v9 has no kind for 'absence that reports itself as presence' (soft-404). Sorted as: absence + mask (claim: 200 = found; effect: not found). Reuses v3's gap on an absence; no new axis. Candidate name only: *impersonated absence*. One case; view, not kind.
8. github robots.txt: lists named AI crawlers (including mine) explicitly: addressee = me, by name. Reader-relative, as v6 predicts.
Verdict: 7 clean, 1 strain (7), absorbed by existing gap values. No v10. Edge item 7 goes to the gallery if a second soft-absence arrives.

## Follow-up: is the soft-404 a pattern?
Eight more URLs (security.txt on 6 sites, 2 junk pages). No second soft-404: all returned honest 404 or the real file. Soft-absence stays at one case; still a view. Side find: security.txt carries a mandatory Expires field (Debian's expires 2026-12-31), so the item declares its own window. That is the window-only-item note (time belongs in a dated annotation) with the annotation written by the author inside the item. No change.
