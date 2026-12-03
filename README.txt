SuperGroups home page - static HTML
===================================

What's in this folder
- index.html   The whole page: layout, styles, script and all text.
- img/         Every photo and the logo used on the page.

How to put it online
- Upload the folder as it is (index.html and the img folder side by side) to any web host.
- No build step, database or server code is needed.
- Fonts (Newsreader) load from Google Fonts, so the page needs internet access to show the right typeface.

How to change text or photos
- All text and photo file names are in one block near the top of the script in index.html, starting with:  const D = {
- To swap a photo, replace the file in img/ with one of the same name, or change its file name in that block.
- Photo framing (which part of each photo shows) is in the "frame" entries in the same block:
  x and y are the focus point in percent, z is the zoom in percent (100 = no zoom).
  "fit": true shows the whole picture without cropping (used for the dashboard screenshot).

Notes
- The Edit page button only works on the claude.ai prototype. In this file it stays hidden.
- Play buttons on the two "How it works" photos show "Video coming soon" until videos are added.
  To add one: put the MP4 file in img/ (letters, numbers, dots, dashes only in the name) and set
  that tile's "video" to its path, e.g. "video": "img/meet-our-panel.mp4".
- "Ask for a demo" buttons open an email to hello@explorastory.in with the subject "SuperGroups: Ask for a demo".
