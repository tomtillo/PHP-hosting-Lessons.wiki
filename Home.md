# PHP-hosting-Lessons

These are some of the things you will invariably use after setting up your own PHP site from scratch 

### Redirection 
Configure you .htaccess to enable redirection 


### Session Variables 
Passing session variables from one page to other using session Variables

***

### Lots of Traffic - From Where ???
Once you set up your site, 
1. Set up your robots.txt
2. Find who is visiting your site ( USER_AGENT)
```
$user_agent = $_SERVER['HTTP_USER_AGENT']; 
```
The result might look like this .
````
HTTP_USER_AGENT = Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36
````
Usually this means - Its a browser and a normal browsing session. 
**Remember -** - The USER_AGENT string can be faked by a script ( by explicitly writing it into its header )

or sometime when Google Bots crawl your page - 

``` HTTP_USER_AGENT = Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html) ```

or Bing bots come to your site.

``` HTTP_USER_AGENT = Mozilla/5.0 (compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) ```

or Baidu bots 
``` HTTP_USER_AGENT = Mozilla/5.0 (compatible; Baiduspider/2.0; +http://www.baidu.com/search/spider.html) ```

The bots take lot of your sites bandwidth ( if your pages are heavily loaded with images ) . You can stop these bots from crawling your site ( at the risk of not indexing them ) by specifying in the _**robots.txt**_ file . ( More about this below)


***

### SEO Tips
**Step 1.** Fetch and Render ( Google Tool )

Force a crawl of google spiders on your site. ( You can give the base url or the direct link to any/all of your pages as well ) . And request to index the page . ( Assuming it meets the google web page quality standards )

![](https://github.com/tomtillo/PHP-hosting-Lessons/blob/master/fetch_render.JPG)

Note : You can request for 
* 500 direct pages and 
* 10 pages **plus** its linked pages  
per month to be indexed by google.

Reference : https://support.google.com/webmasters/answer/6066468

**Step 2.** Submit to Google search console URL crawler

( https://www.google.com/webmasters/tools/submit-url ) You need to set up a google webmaster account first .

### Redirect problems in Chrome - The nasty favicon.ico call by browser
Check out the simple solution to this- 
https://stackoverflow.com/questions/27344435/chrome-favicon-ico-get-request
