## Useful snippets for custom HTML tags or JavaScript variables
_Note: must be wrapped in a `<script>` tag if used in a custom HTML tag_

### Get text value from selected option of a dropdown menu

```
function() {
  var list = document.querySelector('select[name="sort"]');
  return list ? list.options[list.selectedIndex].value : undefined;  
}
```
where markup is:
```
<select name="sort" class="sortDropdown">
       <option value="BestMatch" selected="selected">Best Match</option>
       <option value="LowestPrice">Lowest Price</option>
      <option value="Rating">Rating</option>
</select>
```

[source](https://productforums.google.com/forum/#!topic/tag-manager/458dE0jbZ-k)