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
|Qualifier|Usage|Example|Description|
|---|---|---|---|
| `+` |Joining multiple attributes.|`mg+sp`|Get data values for both Minas Gerais AND Sāo Paulo.|
| `show.depth` |Limit results to specified attribute depth.|`show.5`|Only return data for attributes whose length is 5 characters.|
| `attr.show.depth` |Limit results to specified attribute depth within the specified attribute.|`mg.show.8`|Only return data for attributes whose length is 8 characters (i.e. municipalities) within the state of Minas Gerais.|
| `bra_id.distance` |Show results for all locations within the specified kilometer distance from given location.|`mg030000.90`|Show results for all municipalities within 90 kilometers of Belo Horizonte.|

#<a name="rais-examples" href="#rais-examples">#</a> Rais Examples

###Industries in Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Industries in Minas Gerais (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/mg/show.5/all/
```


###Industries in Location that Employ Occupation
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<font color="#D14">show</font>|<a href="http://dataviva.info/about/classification/cbo/1/">cbo_id</a>|

**Example**: Industries in Minas Gerais that employ Biologists (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|mg|<font color="#D14">show</font>|2211|

```html
http://dataviva.info/rais/2012/mg/show.5/2211/
```


###Occupations in Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

**Example**: Occupations in Minas Gerais (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|mg|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

```html
http://dataviva.info/rais/2012/mg/all/show.4/
```


###Occupations in Location Employed in an Industry
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<a href="http://dataviva.info/about/classification/isic/1/">isic_id</a>|<font color="#D14">show</font>|

**Example**: Occupations in Minas Gerais employed in the Arts and Entertainment Industry (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|mg|r9000|<font color="#D14">show</font>|

```html
http://dataviva.info/rais/2012/mg/r9000/show.4/
```

###Industrial Activity in a Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

**Example**: Industrial Activity in Minas Gerais by Municipality (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">mg.show.8</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/mg.show.8/all/all/
```

###Industrial Activity in a Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

**Example**: Industrial Activity in Minas Gerais by Municipality (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">mg.show.8</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/mg.show.8/all/all/
```

###Locations with a Specified Industrial Activity
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://dataviva.info/about/classification/isic/1/">isic_id</a>|<font color="#1e347b">all</font>|

**Example**: Municipalities in Minas Gerais that have the Arts and Entertainment Industry (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">mg.show.8</font>|r9000|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/mg.show.8/r9000/all/
```

###Locations that Employ a Specified Occupation
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<a href="http://dataviva.info/about/classification/cbo/1/">cbo_id</a>|

**Example**: Municipalities in Minas Gerais that employ Biologists (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">mg.show.8</font>|<font color="#1e347b">all</font>|2211|

```html
http://dataviva.info/rais/2012/mg.show.8/all/2211/
```

###Locations that Employ a Specified Occupation in a Specified Industry
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://dataviva.info/about/classification/isic/1/">isic_id</a>|<a href="http://dataviva.info/about/classification/cbo/1/">cbo_id</a>|

**Example**: Municipalities in Minas Gerais that employ Biologists in the Arts and Entertainment Industry (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">mg.show.8</font>|r9000|2211|

```html
http://dataviva.info/rais/2012/mg.show.8/r9000/2211/
```

#<a name="secex-examples" href="#secex-examples">#</a> Secex Examples

###Exports of Location
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Exports of Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/mg/show.6/all/
```


###Exports of Location to Trade Partner
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<font color="#D14">show</font>|<a href="http://dataviva.info/about/classification/wld/2/">wld_id</a>|

**Example**: Exports of Minas Gerais to China (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg|<font color="#D14">show</font>|aschn|

```html
http://dataviva.info/rais/2012/mg/show.6/aschn/
```


###Export Destinations of Location
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

**Example**: Export Destinations of Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

```html
http://dataviva.info/rais/2012/mg/all/show.5/
```

###Export Destinations of Product from a Location
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://dataviva.info/about/classification/bra/2/">bra_id</a>|<a href="http://dataviva.info/about/classification/hs/2/">hs_id</a>|<font color="#D14">show</font>|

**Example**: Export Destinations of Cars from Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg|178703|<font color="#D14">show</font>|

```html
http://dataviva.info/rais/2012/mg/178703/show.5/
```

###Exports of Location Showing Locations
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

**Example**: Export Destinations of Cars from Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg.show.8|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/show.mg.8/all/all/
```

###Exports of Product by Locations
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://dataviva.info/about/classification/hs/2/">hs_id</a>|<font color="#1e347b">all</font>|

**Example**: Municipalities in Minas Gerais that export Cars (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg.show.8|178703|<font color="#1e347b">all</font>|

```html
http://dataviva.info/rais/2012/show.mg.8/178703/all/
```

###Locations that Export to Destination
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<a href="http://dataviva.info/about/classification/wld/2/">wld_id</a>|

**Example**: Municipalities in Minas Gerais that export to China (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg.show.8|<font color="#1e347b">all</font>|aschn|

```html
http://dataviva.info/rais/2012/show.mg.8/all/aschn/
```

###Locations that Export Product to Destination
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://dataviva.info/about/classification/hs/2/">hs_id</a>|<a href="http://dataviva.info/about/classification/wld/2/">wld_id</a>|

**Example**: Municipalities in Minas Gerais that export Cars to China (201

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|mg.show.8|178703|aschn|

```html
http://dataviva.info/rais/2012/show.mg.8/178703/aschn/
```