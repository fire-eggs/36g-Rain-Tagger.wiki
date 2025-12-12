Tag search is currently limited to "AND" only. This idea is to add an ability to specify an "AND NOT" clause. E.g. "images where tags are CAT and not DOG".

Suggestion: add a button to selected tags to turn them into an "AND NOT" variant. I.e. current selected tags are shown with an 'x' button to remove it; add a second button with a different symbol.

This is in `index.js/renderTags` where the current code:
`<span class="pill ${className}">${tag.tag_name} <button data-id="${tag.tag_id}" type="button">x</button></span>`
would be changed to:
`<span class="pill ${className}">${tag.tag_name} <button data-id="${tag.tag_id}" type="button">x</button><button>y</button></span>`

to add a second button ('y' being a placeholder above). The second button, if clicked, would change the pill state (somehow) to be a "NOT" variant. Once as a not variant, the same buttons are there but the second button changes it back to a regular search. It may make sense to have "NOT" tags be shown below regular search tags.

The buttons can be distinguished using `data-category`, e.g.
```html
<span class="pill ${className}">${tag.tag_name} 
<button data-id="${tag.tag_id}" data-category="and" type="button">x</button>
<button data-id="${tag.tag_id}" data-category="andnot">y</button></span>
```
which the javascript code can references via `button.data.category`.

