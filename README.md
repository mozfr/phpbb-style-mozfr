# MozFR style for phpBB

A phpBB 3.3 child style of prosilver that gives forums.mozfr.org the look of
www.mozfr.org: Inter and Zilla Slab fonts, the mozfr palette, white cards, pill
buttons, the "mozfr" name badge and the dark footer with the rainbow border.
Like www.mozfr.org, it switches between light and dark automatically, following
the visitor's system or browser setting.

It changes no phpBB file. Templates, images and JavaScript all come from
prosilver; the style only adds one stylesheet (`theme/mozfr.css`) on top of
prosilver's. phpBB updates replace `styles/prosilver/` and leave this folder
alone.

Tested on phpBB 3.3.20.

## Files

```
mozfr/
├── style.cfg                 # name, version, "parent = prosilver"
└── theme/
    ├── stylesheet.css        # imports prosilver's stylesheet, then mozfr.css
    ├── mozfr.css             # all the overrides
    ├── en/stylesheet.css     # import prosilver's language stylesheet
    ├── fr/stylesheet.css     #   (the "online" badge image)
    ├── plupload.css          # import prosilver's (attachment uploader)
    ├── print.css             # import prosilver's (print view)
    ├── bidi.css              # import prosilver's (right-to-left languages)
    ├── tweaks.css            # import prosilver's (old Internet Explorer)
    ├── images/no_avatar.gif  # copy of prosilver's (avatar placeholder)
    └── fonts/                # Inter and Zilla Slab (SIL OFL 1.1)
```

phpBB doesn't look up these files in the parent style: templates link them from
the active style's own `theme/` folder, so the style has to provide them.

## Install

1. Copy the `mozfr/` folder into the forum's `styles/` folder
   (so you get `styles/mozfr/style.cfg`).
2. ACP → Customise → Styles → *Install Styles*: install **MozFR**.
3. To try it before everyone else: UCP → Board preferences → My board style → MozFR.
   (This needs "Override user style" turned off in ACP → General → Board settings.)
4. When it's ready: ACP → General → Board settings → Default style → MozFR,
   and turn on "Override user style" so every member gets it.

## Edit

Change `theme/mozfr.css`. Browsers cache it, so after a change either bump
`?v=` on the `mozfr.css` import in `theme/stylesheet.css`, or purge the cache
in the ACP (the main ACP page, "Purge the cache").

Only `mozfr.css` should need edits. Prosilver keeps its markup, so the CSS
targets prosilver's classes: after a phpBB major update, check the result
against the new prosilver.

## Notes

- The "mozfr" badge is drawn in CSS (as on www.mozfr.org), in place of the
  `.site_logo` image. This also replaces the logo override that the live forum
  currently has in `styles/prosilver/theme/colours.css`, which a phpBB
  update would overwrite.
- Other board languages than `en` and `fr` need a
  `theme/<lang>/stylesheet.css` like the two provided, or their "online" badge
  will be missing.
- Extensions that ship CSS for prosilver (`ext/*/styles/prosilver/`) still
  apply: phpBB looks up extension styles through the parent style too.
- Dark mode: the palette is a set of CSS variables at the top of `mozfr.css`,
  with their dark values in the `prefers-color-scheme: dark` section at the end,
  which also overrides the prosilver colours that don't come from the palette.
  New colour rules should use the variables so that they work in both modes.
- Group colours (usernames) and `[color=]` text in posts are written into the
  page by phpBB, so the CSS cannot adapt them to dark mode. Pick group colours
  that read on both backgrounds, for example `E8333F` (red), `2E9E2E` (green)
  and `C77700` (orange).
