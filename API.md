The **DataViva** API is very closely related to the <a href="Database">database structure</a>. The URL path strucuture mirrors both the <a href="Database#wiki-rais">rais YBIO</a> and <a href="Database#wiki-secex">secex YBPW</a> tables.

#<a name="call-structure" href="#call-structure">#</a> Call Structure
The basic strucutre for making either a rais (employment) or secex (exports) API call is very similar. For rais the strucutre is as follows:

```html
http://dataviva.info/rais/**YEAR**/**LOCATION**/**INDUSTRY**/**OCCUPATION**/
```

```html
http://dataviva.info/secex/**YEAR**/**LOCATION**/**PRODUCT**/**DESTINATION**/
```