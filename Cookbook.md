## Twitter
### Display tweets
Use [oauth-twitter-feed-for-developers](https://wordpress.org/plugins/oauth-twitter-feed-for-developers/installation/)

Once instalation and API key filled:

``` php
// In your php file (page.php, index.php ...)
$context['tweets'] = getTweets($tweetCount, $twitterID);
```

``` twig
{# template file: twitterlist.twig #}
<ul class="twitterbox-feed »>
  {% for tweet in tweets %}
    <li class="twitterbox-tweet">{{ tweet.text | twitterify }}</li>
  {% endfor %}
</ul>
```
To parse tweets for links and hashtags:
https://github.com/Upstatement/timber-sugar/blob/master/timber-sugar.php

Add: `.tweetcache` to gitignore.