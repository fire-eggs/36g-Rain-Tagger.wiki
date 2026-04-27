#### Bugs / chores ###
- Lightbox: zoom, but not by mousewheel. zoom control. key.
- Review TODOs in code
- Tag display: alpha / freq toggle (esp. for list mode)
- Refresh doesn't clear last searched tags?
- Use HTML templates rather than dynamic HTML in js?
- Functions too long: [revisit]
  - `renderResults` : 92 lines
  - `performExplore`: 60 lines
  - `reconcileOneDupe`: 70 lines
- Apparently, `addEventListener` is preferred to `onclick`
- Scroll bar in metadata view is invisible / difficult to access
- Scroll bar collision / overlap
- Consider Page Up / Down for page nav, not arrows
- Info pane resize bar doesn't work when showing metadata view
- Lightbox image pan
- Clear select / select all copied to bottom
- Scroll to top, esp. for list mode
- Adding tag when editing an image doesn't go into the master tag list
- larger hitbox to close lightbox [missing the hitbox does a prev-image]
- Any update for Normalize.css?
- Double-click to view in lightbox occasionally fails to update tag list


#### Selection checkbox ###
1. checkbox select for multi / click for single? Who "wins"?
2. See ChatGpt experiment
    1. on-hover behavior
    2. on-check adds to selection list
3. Support list view?

#### Misc
1. Light theme / system theme / other themes
2. "Similarly tagged images"
3. Probability filter for selected image tags?
4. Reconcile dupes will nuke files which are __actual dupes__
5. Changeable thumb size - see + / - experiment
6. Tag cloud: font size controls?
7. Tag cloud: improved performance [each cloud run takes ~2-3 seconds]
8. Secondary tag explore
9. Random "state" is pretty large. Some other way? Store in db? How to reset?
   1. Consider to merely pass the seed?
1. Explore generating thumbnails for view, rather than full image?
   1. Performance is noticeable across the network
1. Means to force re-tagging an image?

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
2. how to open image externally?
3. generate XMP sidecar files
4. Tag admin
    - change 'type' of tag: character/artist/franchise
    - delete tag from all images
    - change sensitivity rating
5. Periodic purge of MRA tags?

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

#### Tag Editing [in progress]
1. Spelling
2. Similarity
   1. Similarity using Damerau-Levenshtein Distance?
3. Display probability for tag editing?
4. Merge tags
5. search by tag category?
6. In progress
   1. Show tag counts in table?
   1. implement delete w/ confirm
   1. very long tag names wrap in tag list
   1. pull categories from db
   1. sample image(s) for edit tag table rows?
      1. can images be fetched w/o filters?

#### Tag Category Editing
1. Add / edit category
1. Implications of delete category?
1. pull categories from db
1. Category colors <-> db
   - generateTagPill - colors + backcolor

#### Model control
1. Tagging model
2. Face model
