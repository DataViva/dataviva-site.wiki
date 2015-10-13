The DataViva API is very closely related to the <a href="Database">database structure</a>. The URL path strucuture mirrors both the <a href="Database#wiki-rais">rais YBIO</a> and <a href="Database#wiki-secex">secex YBPW</a> tables.

#<a name="call-structure-data" href="#call-structure-data">#</a> Call Structure (Data Queries)
The basic structure for making all of the API calls is very similar across the various datasets. The variables are laid as follows:

```html
http://en.dataviva.info/DATASET/YEAR/LOCATION/FILTER_1/FILTER_2/
```

| Dataset| LOCATION      | FILTER 1   | FILTER 2    |
|--------|----------|------------|-------------|
| SECEX  | [bra](http://en.dataviva.info/about/classification/bra/3/) | [hs](http://en.dataviva.info/about/classification/hs/6/)| [wld](http://en.dataviva.info/about/classification/wld/5/)|
| RAIS   | [bra](http://en.dataviva.info/about/classification/bra/3/) | [cnae](http://en.dataviva.info/about/classification/cnae/6/)| [cbo](http://en.dataviva.info/about/classification/cbo/4/)|
| HEDU   | [bra](http://en.dataviva.info/about/classification/bra/3/) | [university](http://en.dataviva.info/about/classification/university/5/) | [course_hedu](http://en.dataviva.info/about/classification/course_hedu/6/) |
| SC     | [bra](http://en.dataviva.info/about/classification/bra/3/) | school (show&#124;all) |[course_sc](http://en.dataviva.info/about/classification/course_sc/5/) |

**SECEX (Exports and Imports)**
```html
http://en.dataviva.info/secex/YEAR/LOCATION/PRODUCT/DESTINATION/
```

**RAIS (Employment and Wages)**
```html
http://en.dataviva.info/rais/YEAR/LOCATION/INDUSTRY/OCCUPATION/
```

**HEDU (Higher Education)**
```html
http://en.dataviva.info/hedu/YEAR/LOCATION/UNIVERSITY/COURSE_HEDU/
```

**SC (School Census)**
```html
http://en.dataviva.info/sc/YEAR/LOCATION/show|all/COURSE_SC/
```

##Reserved Words
<font color="#D14">show</font>, <font color="#1e347b">all</font>

##Qualifiers
|Qualifier|Usage|Example|Description|
|---|---|---|---|
| `_` |Joining multiple attributes.|`4mg_4sp`|Get data values for locations containing either Minas Gerais or Sāo Paulo.|
| `show.depth` |Limit results to specified attribute depth.|`show.5`|Only return data for attributes whose length is 5 characters.|
| `attr.show.depth` |Limit results to specified attribute depth within the specified attribute.|`4mg.show.9`|Only return data for attributes whose length is 9 characters (i.e. municipalities) within the state of Minas Gerais.|

#<a name="rais-examples" href="#rais-examples">#</a> Rais Examples

###Industries in Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Industries in Minas Gerais (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|4mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg/show.6/all/
```


###Industries in Location that Employ Occupation
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/cbo/1/">cbo_id</a>|

**Example**: Industries in Minas Gerais that employ Biologists (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|4mg|<font color="#D14">show</font>|2211|

```html
http://en.dataviva.info/rais/2012/4mg/show.6/2211/
```


###Occupations in Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

**Example**: Occupations in Minas Gerais (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|4mg|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

```html
http://en.dataviva.info/rais/2012/4mg/all/show.4/
```


###Occupations in Location Employed in an Industry
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<a href="http://en.dataviva.info/about/classification/cnae/1/">cnae_id</a>|<font color="#D14">show</font>|

**Example**: Occupations in Minas Gerais employed in the Arts and Entertainment Industry (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|4mg|r90019|<font color="#D14">show</font>|

```html
http://en.dataviva.info/rais/2012/4mg/r90019/show.4/
```

###Industrial Activity in a Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

**Example**: Industrial Activity in Minas Gerais by Municipality (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">4mg.show.9</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/all/all/
```

###Industrial Activity in a Location
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

**Example**: Industrial Activity in Minas Gerais by Municipality (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">4mg.show.9</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/all/all/
```

###Locations with a Specified Industrial Activity
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/cnae/1/">cnae_id</a>|<font color="#1e347b">all</font>|

**Example**: Municipalities in Minas Gerais that have the Arts and Entertainment Industry (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">4mg.show.9</font>|r90019|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/r90019/all/
```

###Locations that Employ a Specified Occupation
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<a href="http://en.dataviva.info/about/classification/cbo/1/">cbo_id</a>|

**Example**: Municipalities in Minas Gerais that employ Biologists (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">4mg.show.9</font>|<font color="#1e347b">all</font>|2211|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/all/2211/
```

###Locations that Employ a Specified Occupation in a Specified Industry
|Year|Location|Industry|Occupation|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/cnae/1/">cnae_id</a>|<a href="http://en.dataviva.info/about/classification/cbo/1/">cbo_id</a>|

**Example**: Municipalities in Minas Gerais that employ Biologists in the Arts and Entertainment Industry (2012)

|Year|Location|Industry|Occupation|
|---|---|---|---|
|2012|<font color="#D14">4mg.show.9</font>|r90019|2211|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/r90019/2211/
```

#<a name="secex-examples" href="#secex-examples">#</a> Secex Examples

###Exports of Location
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Exports of Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg/show.6/all/
```


###Exports of Location to Trade Partner
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/wld/2/">wld_id</a>|

**Example**: Exports of Minas Gerais to China (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg|<font color="#D14">show</font>|aschn|

```html
http://en.dataviva.info/rais/2012/4mg/show.6/aschn/
```


###Export Destinations of Location
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

**Example**: Export Destinations of Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg|<font color="#1e347b">all</font>|<font color="#D14">show</font>|

```html
http://en.dataviva.info/rais/2012/4mg/all/show.5/
```

###Export Destinations of Product from a Location
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<a href="http://en.dataviva.info/about/classification/hs/2/">hs_id</a>|<font color="#D14">show</font>|

**Example**: Export Destinations of Cars from Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg|178703|<font color="#D14">show</font>|

```html
http://en.dataviva.info/rais/2012/4mg/178703/show.5/
```

###Exports of Location Showing Locations
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

**Example**: Export Destinations of Cars from Minas Gerais (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg.show.9|<font color="#1e347b">all</font>|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/all/all/
```

###Exports of Product by Locations
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/hs/2/">hs_id</a>|<font color="#1e347b">all</font>|

**Example**: Municipalities in Minas Gerais that export Cars (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg.show.9|178703|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/178703/all/
```

###Locations that Export to Destination
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|<a href="http://en.dataviva.info/about/classification/wld/2/">wld_id</a>|

**Example**: Municipalities in Minas Gerais that export to China (2012)

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg.show.9|<font color="#1e347b">all</font>|aschn|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/all/aschn/
```

###Locations that Export Product to Destination
|Year|Location|Product|Trade Partner|
|---|---|---|---|
|<a href="#data-year">year</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/hs/2/">hs_id</a>|<a href="http://en.dataviva.info/about/classification/wld/2/">wld_id</a>|

**Example**: Municipalities in Minas Gerais that export Cars to China (201

|Year|Location|Product|Trade Partner|
|---|---|---|---|
|2012|4mg.show.9|178703|aschn|

```html
http://en.dataviva.info/rais/2012/4mg.show.9/178703/aschn/
```

#<a name="hedu-examples" href="#hedu-examples">#</a> Higher Education Examples

###Universities in Location
|Year|Location|University|Course|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Universities in Minas Gerais (2012)

|Year|Location|University|Course|
|---|---|---|---|
|2012|4mg|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

```html
http://en.dataviva.info/hedu/2012/4mg/show/all/
```

###Courses (majors) Taught at a University
|Year|Location|University|Course|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<a href="http://en.dataviva.info/about/classification/university/5/">university_id</a>|<font color="#D14">show</font>|

**Example**: Courses (Majors) taught at UFMG (Universidade de Minas Gerais) in 2012

|Year|Location|University|Course|
|---|---|---|---|
|2012|4mg|00575|<font color="#D14">show</font>|

```html
http://en.dataviva.info/hedu/2012/4mg/00575/show/
```

###Universities in a Location That Have a Course (Major)
|Year|Location|University|Course|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<a href="http://en.dataviva.info/about/classification/course_hedu/6/">course_hedu_id</a>|

**Example**: Universities in Minas Gerais that teach Computer Science (2012)

|Year|Location|University|Course|
|---|---|---|---|
|2012|4mg|<font color="#D14">show</font>|481C01|

```html
http://en.dataviva.info/hedu/2012/4mg/show/481C01/
```

#<a name="sc-examples" href="#sc-examples">#</a> School Census Examples

###Courses in Location
|Year|Location|School|Course|
|---|---|---|---|
|<a href="#data-year">year</a>|<a href="http://en.dataviva.info/about/classification/bra/3/">bra_id</a>|<font color="#D14">show</font>|<font color="#1e347b">all</font>|

**Example**: Courses in Minas Gerais (2012)

|Year|Location|School|Course|
|---|---|---|---|
|2012|4mg|<font color="#D14">all</font>|<font color="#1e347b">show</font>|

```html
http://en.dataviva.info/sc/2012/4mg/all/show/
```

#<a name="call-structure-attr" href="#call-structure-attr">#</a> Call Structure (Attr Queries)
To reduce redundancy in the data queries (shown above), only the IDs of the entities are returned. Thus, the user may be interested in building a lookup dictionary of meta data for any attributes returned by their data query. The Attr API includes the ability to look up individual records (e.g. What is the name for the HS product with the ID 010101?), a filtered set of records (e.g. what are all of the 2 digit HS products?) or all of them. The sample data call structure is shown below:

```html
http://en.dataviva.info/attrs/ATTR_TYPE/ID:OPTIONAL/
```


#<a name="attr-examples" href="#attr-examples">#</a> Attrs Examples

###Brazilian Locations (states, meso regions, planning regions and municipalities)

**ATTR_TYPE:**

bra

**Depths:**

|1 Digit|3 Digit|5 Digit|7 Digit|9 Digit|
|---|---|---|---|---|
|Regions|States|Meso Regions|Micro Regions|Municipalities|

**Example**: Municipalities in Minas Gerais

|Attr Type|ID|
|---|---|
|bra|4mg.show.9|

```html
http://en.dataviva.info/attrs/bra/4mg.show.9/
```

**Example**: All of the States in Brazil

|Attr Type|ID|
|---|---|
|bra|show.2|

```html
http://en.dataviva.info/attrs/bra/show.2/
```

###Industries (CNAE)

**ATTR_TYPE:**

cnae

**Depths:**

|1 Digit|3 Digit|5 Digit|
|---|---|---|
|Sector|Division|Class|

**Example**: Classes in the Wholesale and Retail Sector

|Attr Type|ID|
|---|---|
|cnae|a.show.6|

```html
http://en.dataviva.info/attrs/cnae/a.show.6/
```

**Example**: All Divisions

|Attr Type|ID|
|---|---|
|cnae|show.3|

```html
http://en.dataviva.info/attrs/cnae/show.3/
```

###Occupations (CBO)

**ATTR_TYPE:**

cbo

**Depths:**

|1 Digit|4 Digit|
|---|---|
|Main Group|Family|

**Example**: Families in the Skilled Workers Main Group

|Attr Type|ID|
|---|---|
|cbo|3.show.4|

```html
http://en.dataviva.info/attrs/cbo/3.show.4/
```

**Example**: All Occupations at All Levels of Nesting

|Attr Type|ID|
|---|---|
|cbo||

```html
http://en.dataviva.info/attrs/cbo/
```

###Products (HS)

**ATTR_TYPE:**

hs

**Depths:**

|2 Digit|6 Digit|
|---|---|---|
|Section|Position|

**Example**: HS Positions in the Mineral Products Section

|Attr Type|ID|
|---|---|
|hs|05.show.6|

```html
http://en.dataviva.info/attrs/hs/05.show.6/
```

**Example**: All Sections

|Attr Type|ID|
|---|---|
|hs|show.2|

```html
http://en.dataviva.info/attrs/hs/show.2/
```

###Countries (WLD)

**ATTR_TYPE:**

wld

**Depths:**

|2 Digit|5 Digit|
|---|---|
|Continent|Country|

**Example**: Countries in South America

|Attr Type|ID|
|---|---|
|wld|sa.show.5|

```html
http://en.dataviva.info/attrs/wld/sa.show.5/
```

**Example**: All Countries

|Attr Type|ID|
|---|---|
|wld|show.5|

```html
http://en.dataviva.info/attrs/wld/show.5/
```

###Universities (UNIVERSITY)

**ATTR_TYPE:**

university

**Depths:**

|5 Digit|
|---|
|University|

**Example**: All Universities

|Attr Type|
|---|
|university|

```html
http://en.dataviva.info/attrs/university/
```

###Majors (COURSE_HEDU)

**ATTR_TYPE:**

course_hedu

**Depths:**

|2 Digit|6 Digit|
|---|---|
|Field|Major|

**Example**: Majors in Humanities

|Attr Type|ID|
|---|---|
|course_hedu|22.show.6|

```html
http://en.dataviva.info/attrs/course_hedu/22.show.6/
```

**Example**: All Majors

|Attr Type|ID|
|---|---|
|course_hedu|show.6|

```html
http://en.dataviva.info/attrs/course_hedu/show.6/
```

###Basic Courses (COURSE_SC)

**ATTR_TYPE:**

course_sc

**Depths:**

|2 Digit|6 Digit|
|---|---|
|Field|Course|

**Example**: Courses in Business and Management

|Attr Type|ID|
|---|---|
|course_sc|04.show.6|

```html
http://en.dataviva.info/attrs/course_sc/04.show.6/
```

**Example**: All Courses

|Attr Type|ID|
|---|---|
|course_sc|show.6|

```html
http://en.dataviva.info/attrs/course_sc/show.6/
```