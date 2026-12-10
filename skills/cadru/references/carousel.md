# Instagram carousels

Slides 1080 px wide whose photos continue into each other when swiped. Formats 4:5, 1:1 or 9:16.

## Three ways to build one

- `create_carousel` with `story`: every slide in order, up to 20 - a cover (a title over a photo, or on paper), a photo with a short line under it (style `full` puts the line over the photo; `span` 2 stretches it over two slides), two photos stacked, or a slide of words only (light or dark). Best for anything with a thread.
- `create_carousel` with only `photos` (and `title`, `subtitle`, `text_pages`, `captions`), arranged by a layout.
- `lay_out_post`: the same, from photos the person already added to the post's Library in the editor. It replaces what is on the slides; the Library stays; `undo_post` takes it back.

## Like one from the Feed

When they give a Feed link (cadru.photo/c/...) or want "something like the ones in the Feed": `browse_feed` to see them (show its picture and let them choose, or propose the one that fits their photos and story), then `use_template`. It takes that carousel's arrangement frame by frame with the person's photos, never its photos, words, logos or drawings. Then write the person's own words over every filler text it lists (`edit_post` `update` text) and fill or remove the empty frames. Better than a plain layout when they want something with more character.

## The editorial work is yours

Making a carousel from an article, notes or an idea:
- the strongest photos, in story order
- a short title (2-6 words), maybe a one-line subtitle
- a few text pages, one idea each, under ~140 characters, between the photo slides
- open strong, end on the line people should keep

Keep words few; the photos carry it. Write in the language of the source.

## Seams

Text or photos crossing the line between two slides are intended: that is what makes a carousel flow on swipe. When `check_post` lists words across a swipe, leave the ones the person or the design put there on purpose; fix only words that became hard to read.

## Clips

MP4/MOV clips can sit on a slide like photos. A slide with a clip is exported in the editor, not by `export_post`.
