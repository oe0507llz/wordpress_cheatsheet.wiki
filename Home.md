# Wordpress Tricks and Debug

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

#### How do I set a featured image (thumbnail) by image URL when using wp_insert_post()?
https://wordpress.stackexchange.com/questions/40301/how-do-i-set-a-featured-image-thumbnail-by-image-url-when-using-wp-insert-post

#### How to Fix FTP Permission Errors on Google Cloud
https://www.onepagezen.com/fix-ftp-permission-errors-google-cloud/

#### How to Resize the Large PayPal Button in WordPress
https://cre8tivediva.com/how-to-resize-the-large-paypal-button-in-wordpress/

#### How to Remove Author Name from WordPress Posts (2 Easy Ways)
https://www.wpbeginner.com/wp-themes/how-to-remove-author-name-from-wordpress-posts/
```
get_the_author()
```

#### Display time of post
https://en.forums.wordpress.com/topic/display-time-of-post/ <br>
going to Menu -> Settings and under ‘Date Format’ select ‘Custom’ and enter this format
```
l, j F Y, G:i
```

#### Can I Change The Site Title And Tagline Font Sizes?
https://www.prodesigns.com/wordpress-themes/support/topic/can-i-change-the-site-title-and-tagline-font-sizes
```
.site-title a{
   font-size: 40px;
}
```

#### How to Fix the “Is its parent directory writable by the server?” WordPress Error
https://www.hostinger.com/tutorials/fix-the-is-its-parent-directory-writable-by-the-server-wordpress-error

#### Problem with center-aligned image captions
https://wordpress.org/support/topic/problem-with-center-aligned-image-captions/
```
figcaption {
    text-align: center;
}
```

#### Wordpress Plugin Installation - Failed to connect to FTP Server
https://stackoverflow.com/questions/21316282/wordpress-plugin-installation-failed-to-connect-to-ftp-server-safest-solutio
```
define('FS_METHOD', 'direct');
```