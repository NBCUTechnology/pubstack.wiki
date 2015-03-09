In order to use XHProf, follow these steps:

1. Enable `devel` module, `drush pm-enable devel --yes`
2. Go to `admin/config/development/devel`
3. Check the "Enable profiling of all page views and drush requests."

Hit any page and you should see a hyperlink to "XHProf Output." in the footer of the page. Alternatively, you can access it from [xhprof.pubstack.dev](http://xhprof.pubstack.dev).

**Warning** Remember to comment out that line once you are done, otherwise your virtual memory will start filling up your drive.