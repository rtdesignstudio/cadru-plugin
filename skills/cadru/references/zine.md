# Zines

An 8-page booklet printed on one sheet of A4 (or US Letter), one side, folded three times and cut once. `create_zine` makes it in the person's account; `list_account_posts` with kind `zine` lists theirs; `get_post`, `render_post`, `edit_post` and `check_post` work on it. The person makes the print PDF (the folded sheet) in the zine editor.

## Pages

Slides 0-7:
- 0 = the cover (the title is set on it)
- the spreads 2-3, 4-5, 6-7 (photos and words may run across their folds)
- the last = the back

## Layouts (`pages`)

`single`, `mosaic2` / `mosaic3` / `mosaic4`, `pano` (one photo across the spread, on page 2, 4 or 6, with `empty` after it), `heroLeft` / `heroRight`, `pairs`, `framed`, or `empty`. By default one photo per page, the first on the cover. Photos beyond the frames wait in the Library; frames without a photo stay empty and marked.

`like` takes the arrangement of a zine from Cadru's Feed (its code or a cadru.photo/z/<code> link), never its photos or words.

## A good zine

Eight pages is short: pick the photos that tell it, give the cover a title of a few words, and use one empty page or the back for a line of text if the story needs it. Show the preview, give the link, say the PDF is made in the editor.
