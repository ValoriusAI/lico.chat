# Website assets

- `favicon.svg` uses the Lico client's `apps/desktop/assets/brand/lico-app-icon.svg`
  with a rounded outer mask. The navigation, chat avatars, guide headers and
  footers reuse this file. The 192px and 512px manifest icons use the same
  artwork. The 180px Apple touch icon retains the full square for iOS masking.
- `lico-wordmark.svg` contains the original rounded lettering shared by the
  homepage heading and the conversation list. The violet dot echoes the star
  on the mascot.
- `lico-mark.svg` is the full-length mascot illustration for guide heroes.
  The interactive character on the homepage is rendered by `/lico.js`.
- `og-card.png` is the 1200×630 social preview card, rendered from the mark and
  the site's display type.
- `fonts/bricolage-grotesque.woff2` is Bricolage Grotesque, sourced from Google
  Fonts. Its SIL Open Font License is in `fonts/OFL-Bricolage-Grotesque.txt`.
- `fonts/noto-sans-sc.woff2` is a Google Fonts Noto Sans SC subset containing the
  Chinese and full-width punctuation characters used by this site. Its SIL Open
  Font License is in `fonts/OFL-Noto-Sans-SC.txt`. If Chinese copy adds characters,
  refresh the subset from the font's official distribution.

All served assets are local to this site. The Lico client's avatar and
expression preset pack, its manifest and the export/render pipeline live in
the Lico client repository; this site keeps only the assets it renders.
Design explorations, reference images and review screenshots are development
material and are not published.
