# Welcome to the wordpress wiki!

#### To create slug the same way that WordPress does use this:
https://codex.wordpress.org/Function_Reference/sanitize_title
```
<?php
  $new_url = sanitize_title('This Long Title is what My Post or Page might be');
  echo $new_url;
?>
```
It should return a formatted value, the output would be this: 
`this-long-title-is-what-my-post-or-page-might-be`
