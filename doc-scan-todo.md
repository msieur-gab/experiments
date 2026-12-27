# Doc Scan: to do

In the order we would build them. Each step is useful by itself.

## 1. Faster and more accurate page detection

- [ ] **Measure first.** Note the ms/frame shown under the camera on the phone, before and after.
- [ ] **Detect on a small live image.** Keep 4K for the capture only; shrinking every 4K frame
  probably slows the live view.
- [ ] **Refine the edges after the capture.** The ML model sees the picture at 224×224, so one of its
  pixels covers about 17 in a 4K frame. Search the full-size image around the lines it found and
  snap to the real paper edge.
- [ ] **Average the corners** over a few steady frames to remove the jitter.
- [ ] **Run detection in the background** (web worker) so the outline stays smooth.
- [ ] **Try several processor cores.** Needs server headers (COOP/COEP) that GitHub Pages can't send
  and Netlify can. Only worth moving if the measurements show it.

## 2. Several pages in one document

- [ ] **Page strip** at the bottom: reorder, retake or delete each page. Manual capture at first.
- [ ] **Finish** gives one PDF, one Markdown file, or both.
- [ ] **Read the text in the background** while scanning continues.

## 3. Auto mode

Depends on the edge refinement in step 1, because nobody checks the corners by hand.

- [ ] **Capture by itself** when the page is found, sharp and steady for about half a second, with a
  small vibration or flash.
- [ ] **Wait for the next page:** don't take the same one twice.
- [ ] **Flag pages with a low score** for a check instead of guessing.

## Also

- [ ] **Leave areas out of the text.** Graphs, diagrams and schematics have labels that blend into
  the paragraphs and make them hard to follow. Let the user draw one or more areas on the
  straightened page that are not read. The picture itself stays untouched in the scan.
  - Areas can be moved, resized and removed before pressing Read text.
  - Text around an area keeps its paragraphs.
  - Open question: leave a marker such as `[figure]` in the Markdown, or nothing at all.
