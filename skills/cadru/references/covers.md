# Covers and converting between formats

## Covers

`create_cover` makes a single-picture post from one photo, at the size a network wants:
- a LinkedIn, Facebook or YouTube cover
- a link image (og-image, 1200x630)
- a round profile photo

with an optional title. Each network crops covers differently: keep words and faces in the area every screen shows, which `check_post` reports. One cover post can hold up to 10 versions side by side (`edit_post` `duplicate_slide`, then change the copy); each exports as its own file. Keep every version's words on its own slide.

## From one format to another

"Make a zine of my carousel", "a LinkedIn cover from this", "an album from these slides": `convert_post` makes a NEW post and leaves the original unchanged. Targets:
- carousel: 4:5, 1:1, 9:16
- zine: `zine-a4`, `zine-letter` (exactly 8 pages)
- album: `album-l` / `album-m` (square 29.4 / 21 cm), hardcover A4 or US Letter, or pages to print at home
- cover: `cover-linkedin`, `cover-facebook`, `cover-youtube`, `og-image`, `profile`

The result is a new first arrangement (photos in reading order, the largest words as the title, other lines kept where they fit), not a pixel copy. Look at it, improve it with `edit_post`, and run `check_post` before showing it.
