### Bugs / chores ###
- ~~No selection: disable selection-driven functions~~
- ~~Init the MRA div on app start~~
- ~~Gallery directory order is by database order, not alphabetic~~
- ~~Character tags are not shown w/their color in info pane when added from MRA or add-tag~~
- ~~Need to update `init_tagging` in db.py to add the `mark` column?~~
- ~~db init needs update for new tag types?~~
- ~~Revisit "reconcile dupes auto del" using os.walk?~~
- ~~Use `os.path.exists` instead of `isfile`?~~
- ~~innerHTML: use textContent or createElement?~~
- ~~"Per page" alignment and spacing messed up thanks to progress bar~~
- Lightbox: zoom, but not by mousewheel. zoom control. key.
- Review TODOs in code
- Tag display: alpha / freq toggle (esp. for list mode)
- Refresh doesn't clear last searched tags?
- Use HTML templates rather than dynamic HTML in js?
- Functions too long:
  - `renderResults` : 92 lines
  - `performExplore`: 60 lines
  - `reconcileOneDupe`: 70 lines
- Apparently, `addEventListener` is preferred to `onclick`
- why is resize of info pane performing text selection?
- 'previous' page button not disabled if zero images match search

### Selection checkbox ###
1. Latest ChatGpt
    1. on-hover behavior
    2. on-check adds to selection list
    3. select all / clear
2. Support list view?


             1. Latest ChatGpt
             2. Support list view?
        3. Misc
             1. Light theme / system theme / other themes
             2. "Similarly tagged images"
             3. ~~Reconcile dupes: make it so keep/remove/etc buttons don't keep shifting position while navigating images~~
             4. Probability filter for selected image tags?
             5. Reconcile dupes will nuke files which are __actual dupes__
             6. Right/left arrow keys: next/prev page in gallery
             7. How to dynamically change size of gallery thumbs? Modify img.result style?, how?
        4. Tag cloud
        5. Tag List
             1. LibrePhotos: all tags, with image
             2. Sort: alphabetic / frequency; asc / desc
             3. Filter: user-defined tags; general/sensitive/explicit/etc
             4. paging by alphabetic?
        6. SD Gallery / Zoph thoughts
             1. consider ideas from gallery view
                 1. display tags w/image
                 2. view/edit/del icons per image
                 3. smaller thumbs?
                 4. alphabetic paging
                 5. sort: name/freq/sensitivity
             2. Random images
        7. Rating / Stars
             1. Latest ChatGpt
             2. Add to db
             3. When does user get to edit?
                 Make sense to display w/each image?
        8. Edit / view an image
             1. Lightbox
             2. Sensitivity rating
             3. Tags
             4. Rating / Stars
             5. Favorite
             6. Metadata
                 Tags from EXIF: [IPTC:Keywords][XMP-DC:subject]
        9. Admin / tools
             1. run the tagger, with progress
             2. how to open image externally?
             3. generate XMP sidecar files
             4. Tag admin
                 change 'type' of tag: character/artist/franchise
                 delete tag from all images
                 change sensitivity rating
             5. Periodic purge of MRA tags?
        10. Improved search
              1. AND NOT
              2. OR ?
        11. Big Ideas
              1. Albums
              2. Folders
                 the database has all folders - need access gui
                    view by folder
                    tag by folder
                    move among folders
              3. Face recognition
              4. Metadata
              5. Timeline
              6. Location
              7. Create a docker image
              8. Image modification
                 Rotate / flip; crop / resize
              9. Image similarity
              10. Switch between different trees / databases
        12. Tag Editing
              1. Spelling
              2. Similarity
              3. Sub-category
                 Character
                 Franchise / Copyright
                 Artist
              4. Display probability for tag editing?
        13. Model control
              1. Tagging model
              2. Face model