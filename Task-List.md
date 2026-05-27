#### Tag Editing [in progress]
1. Layout issues
   1. very long tag names wrap in tag list
   1. After edit/save, buttons are mis-aligned
2. Merge tags
3. Filter by tag category
4. Show tag counts in table?
1. pull categories from db
1. sample image(s) for edit tag table rows?
      1. can images be fetched w/o filters?
1. fetchAllTags issues? i.e. after tag category edit, change not reflected until restart web.py?
1. New tags won't be visible in tag list because tag count is zero

#### Bugs / chores ###
- Cloud: add 'ignore sexiness' option
- set_dir_tag utility needs to update tag count, esp. for new tags
- set_dir_tag utility should deal with trailing slash in path
- Lightbox: zoom, but not by mousewheel. zoom control. key.
- Review TODOs in code
- Tag display: alpha / freq toggle (esp. for list mode)
- Refresh doesn't clear last searched tags?
- Use HTML templates rather than dynamic HTML in js?
- Functions too long: [revisit]
  - `renderResults` : 68 lines
  - `performExplore`: 60 lines
  - `reconcileOneDupe`: 82 lines
  - `updateInfoPane`: 54 lines
  - `performRandom` : 45 lines
- Scroll bar in metadata view is invisible / difficult to access
- Scroll bar collision / overlap
- Consider Page Up / Down for page nav, not arrows
- Info pane resize bar doesn't work when showing metadata view
- Lightbox image pan
- Scroll to top, esp. for list mode
- Adding tag when editing an image doesn't go into the master tag list
- Any update for Normalize.css?
- "Database is locked" exception handling

#### Misc
1. System theme / other themes
2. "Similarly tagged images"
3. Probability filter for selected image tags?
4. Reconcile dupes will nuke files which are __actual dupes__
5. Changeable thumb size - see + / - experiment
6. Tag cloud: font size controls?
7. Tag cloud: improved performance [each cloud run takes ~2-3 seconds]
9. Random "state" is pretty large. Some other way? Store in db? How to reset?
   1. Consider to merely pass the seed?
1. Explore generating thumbnails for view, rather than full image?
   1. Performance is noticeable across the network
1. Means to force re-tagging an image?
1. When removing searched tags from images, next/prev page logic 'skips' images
   1. e.g. search for 'ranguage'. delete from image #25 in page of 25. go to next page. the first image on page 2 is actually "original" image #27; "original" image #26 is now part of page 1 due to the sql query logic.
1. Random search has performance issues
   1. search by tags - "no_humans" - 767 pages - "goto last" is instant
   1. random - 1108 pages - "goto last" takes 10+ seconds
1. Purge MRA tags
1. Update tag counts periodically? On change?
1. Web failure responses
   1. rework all instances of `throw new Error()`? Each one is caught and logged to console immediately...
1. Reconcile dupes: consider moving nav buttons to top
1. Reconcile dupes: `highlightStringDiff` is massively wrong if tag differences are significant

#### Tag Category Editing
1. Add / edit category
1. Implications of delete category?
1. pull categories from db
1. Category colors <-> db
   - generateTagPill - colors + backcolor

#### Tag List
1. LibrePhotos: all tags, with image
2. Sort: alphabetic / frequency; asc / desc
3. Filter: user-defined tags; general/sensitive/explicit/etc
4. paging by alphabetic?

#### Explore other projects
1. SD Gallery
2. Zoph
3. TagGui
4. ImageTagger [github.com/artemyvo/ImageTagger]
5. LibrePhotos
   1. All tags, with image
6. SD Gallery / Zoph thoughts
    1. consider ideas from gallery view
      1. display tags w/image
      2. view/edit/del icons per image
      3. smaller thumbs?
      4. alphabetic paging
      5. sort: name/freq/sensitivity

#### Rating / Stars
1. See ChatGpt project
2. Add to db
3. When does user get to edit? Make sense to display w/each image?
4. Filter by stars

#### Edit / view an image
1. Lightbox
2. Sensitivity rating
3. Tags
4. Rating / Stars ; [XMP-XMP:Rating]?
5. Favorite
6. ~~Metadata~~
    - Tags from EXIF: [IPTC:Keywords][XMP-DC:subject]?
    - Info from EXIF: [IPTC:caption-abstract][IFD0:Image Description]

#### Admin / tools
1. run the tagger, with progress
2. how to open image externally? [implemented, works only locally]
3. generate XMP sidecar files
4. Edit sensitivity rating for an image
5. Need a periodic purge of MRA tags

#### Improved search
1. AND NOT
2. OR ?

#### Big Ideas
1. Albums
2. Folders
    1. the database has all folders - need access gui
    1. view by folder
    1. tag by folder
    1. move among folders
3. Face recognition
5. Timeline
6. Location
7. Create a docker image
8. Image modification
    1. Rotate / flip; crop / resize
9. Image similarity
10. Switch between different trees / databases
11. Spell checking for tags
12. Tag similarity using Damerau-Levenshtein Distance (?) Soundex?
13. Stats - a la SD Gallery
