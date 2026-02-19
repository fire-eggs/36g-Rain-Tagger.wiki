db.py, `get_images_by_tag_ids`. Two SQL queries; first query to get the count, second query to get the image ids. 
- Must be some way to combine the two queries
- `order by directory.directory`: orders by directories, alphabetical
- `order by max(image_tag.prob) desc`: most probable tag matches first
- `order by image_id desc`: most recently added images first
- `order by random()`: pure random, per every page [see other wiki page for stable random]
- Requires one or more tag ids; need a mechanism to get every image
