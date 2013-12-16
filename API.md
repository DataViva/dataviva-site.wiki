The DataViva API is very closely related to the <a href="Database">database structure</a>. The URL path strucuture mirrors both the <a href="Database#wiki-rais">rais YBIO</a> and <a href="Database#wiki-secex">secex YBPW</a> tables.

#<a name="call-structure" href="#call-structure">#</a> Call Structure
The basic strucutre for making either a rais (employment) or secex (exports) API call is very similar. For rais the strucutre is as follows:

```html
http://dataviva.info/rais/YEAR/LOCATION/INDUSTRY/OCCUPATION/
```

```html
http://dataviva.info/secex/YEAR/LOCATION/PRODUCT/DESTINATION/
```

##Reserved Words
<font color="#D14">show</font>, <font color="#1e347b">all</font>

##Qualifiers

#<a name="rais-examples" href="#rais-examples">#</a> Rais Examples

###Industries In Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<year_id>|<bra_id>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Industries in Minas Gerais (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

`http://dataviva.info/rais/2012/mg/show.5/all/`


###Industries In Location That Employ Occupation
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<year_id>|<bra_id>|<font color="#D14">show</font>|<cbo_id>|

**Example**: Industries in Minas Gerais that employ Biologists (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

`http://dataviva.info/rais/2012/mg/show.5/2211/`