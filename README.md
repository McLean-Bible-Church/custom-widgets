# custom-widgets

This repo now only hosts **CSS overrides for stock MinistryPlatform (MP)
widgets**. There is no widget code here any more.

The files in [`styles/`](styles/) are served by GitHub Pages at:

```
https://mclean-bible-church.github.io/custom-widgets/styles/<file>.css
```

and attached to an MP widget through its `customcss` attribute. See
[`styles/README.md`](styles/README.md) for usage, cache behaviour, and what
each file does.

## Files in use on mcleanbible.org

As of a 2026-12-01 scan of public mcleanbible.org pages, these stylesheets are
in use (page list per `styles/README.md`):

| File | Widget | Pages |
| ---- | ------ | ----- |
| `styles/PlanYourVisit.css` | `mpp-plan-your-visit` | `/arlington/plan-your-visit/` |
| `styles/CleanOpp.css` | `mpp-opportunity-details` | `/opportunity-details/` |
| `styles/Eventfindernotools.css` | `mpp-opportunity-finder` | `/opportunity-finder/` |

The other files in `styles/` are kept on purpose; check `styles/README.md`
before removing or renaming any of them, since a page may still reference the
Pages URL or its `my.mcleanbible.org/CustomFiles/` original.

## Removed widget code

The custom widget code (`NewPerson/`, `SubscribeToPublication/`, and
`dist/js/forceLogin.js`) was removed on 2026-12-01 after the pages that used it
(`/new-person-dashboard` and `/new-family`) were taken down. It is still
available in git history.
