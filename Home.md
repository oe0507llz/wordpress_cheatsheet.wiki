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

#### Proper formatting of post_date for wp_insert_post?
https://wordpress.stackexchange.com/questions/37163/proper-formatting-of-post-date-for-wp-insert-post
```
$postdate = '2010-02-23 18:57:33';
```

#### Wordpress cronjob every 3 minutes
https://stackoverflow.com/questions/39442982/wordpress-cronjob-every-3-minutes