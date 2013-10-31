The **DataViva** database uses a series of relational disaggregate MySQL tables to reduce redundancy and improve data query time.

#<a name="names" href="#wiki-names">#</a> Naming Convention
To simplify naming the various disaggregate data tables (and also some attribute tables), we adhere to the following abbreviations:

<table>
	<thead>
		<th>Category</th>
		<th>Table Name Abbreviation</th>
		<th>Key</th>
	</thead>
	<tbody>
		<tr>
			<td>Year</td>
			<td>y</td>
			<td>year</td>
		</tr>
		<tr>
			<td>Brazilian Location</td>
			<td>b</td>
			<td>bra_id</td>
		</tr>
		<tr>
			<td>Industry</td>
			<td>i</td>
			<td>isic_id</td>
		</tr>
		<tr>
			<td>Occupation</td>
			<td>o</td>
			<td>cbo_id</td>
		</tr>
		<tr>
			<td>Product</td>
			<td>p</td>
			<td>hs_id</td>
		</tr>
		<tr>
			<td>Trade Partner</td>
			<td>w</td>
			<td>wld_id</td>
		</tr>
	</tbody>
</table>

#<a name="attrs" href="#wiki-attrs">#</a> Attribute Tables
Each data point often has multiple indexes that may correspond to locations, occupations, and so on. The data tables for those data points store small **VARCHAR** values as indexes that are Foreign Keys to an appropriate attribute table.

##<a name="attrsbra" href="#wiki-attrsbra">#</a> Brazilian Locations
There are 4 tables that store data regarding Brazilian Locations.

###General Attributes
> **MySQL Table:** attrs_bra

**DataViva** uses a custom nested ID structure for Brazilian Locations. Out of 8 digits, each 2 digits represent a different level of nesting: State, Mesoregion, Microregion, Municipality. In addition, Minas Gerais has planning regions that use the following format: **mgplr##**

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>The main ID used site-wide, matching "bra_id" in the various data tables.</td>
		</tr>
		<tr>
			<td>id_ibge</td>
			<td>IBGE ID used for matching RAIS data.</td>
		</tr>
		<tr>
			<td>id_mdic</td>
			<td>MDIC ID used for matching SECEX data.</td>
		</tr>
		<tr>
			<td>name_en</td>
			<td>The English name for a location.</td>
		</tr>
		<tr>
			<td>name_pt</td>
			<td>The Portuguese name for a location.</td>
		</tr>
		<tr>
			<td>gender_pt</td>
			<td>The Portuguese gender for a location.</td>
		</tr>
		<tr>
			<td>plural_pt</td>
			<td>Whether a location name is plural in Portuguese.</td>
		</tr>
		<tr>
			<td>article_pt</td>
			<td>Whether the Portuguese name requires an article when conjugated in a sentence.</td>
		</tr>
		<tr>
			<td>color</td>
			<td>The DataViva generated color to represent this location (unique by states).</td>
		</tr>
	</tbody>
</table>

###Planning Regions
> **MySQL Table:** attrs_bra_pr

A lookup table to determine which municipalities are in which planning region (Minas Gerais only). Used in the first step of cleaning the raw data, to aggregate municipality data to the appropriate planning regions.

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>pr_id</td>
			<td>Planning Region ID that corresponds to the IDs in the General Attribute table.</td>
		</tr>
		<tr>
			<td>bra_id</td>
			<td>Municipality ID that corresponds to the IDs in the General Attribute table.</td>
		</tr>
	</tbody>
</table>

###Municipality Distance
> **MySQL Table:** attrs_bb

A lookup table to determine which municipalities are in which planning region (Minas Gerais only).

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>bra_id_origin</td>
			<td>Municipality ID that corresponds to the IDs in the General Attribute table.</td>
		</tr>
		<tr>
			<td>bra_id_dest</td>
			<td>Municipality ID that corresponds to the IDs in the General Attribute table.</td>
		</tr>
		<tr>
			<td>distance</td>
			<td>The geographical distance, in kilometers, between "bra_id_origin" and "bra_id_dest".</td>
		</tr>
	</tbody>
</table>

###Population
> **MySQL Table:** attrs_yb

A lookup table showing municipality population by year.

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>year</td>
			<td>Self Explanatory</td>
		</tr>
		<tr>
			<td>bra_id</td>
			<td>Municipality ID that corresponds to the IDs in the General Attribute table.</td>
		</tr>
		<tr>
			<td>population</td>
			<td>Population of the given municipality, in the given year.</td>
		</tr>
	</tbody>
</table>

##<a name="attrsisic" href="#wiki-attrsisic">#</a> Industries
> **MySQL Table:** attrs_isic

Industries in **DataViva** are categorized using the [International Standard Industrial Classification](http://unstats.un.org/unsd/cr/registry/regcst.asp?Cl=27), or "ISIC".

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>The main ID used site-wide, matching "isic_id" in the various data tables.</td>
		</tr>
		<tr>
			<td>name_en</td>
			<td>The shortened English name for an Industry.</td>
		</tr>
		<tr>
			<td>desc_en</td>
			<td>The longer English name for an Industry, directly corresponding to their ISIC name.</td>
		</tr>
		<tr>
			<td>keywords_en</td>
			<td>Comma separated English keywords that help searching.</td>
		</tr>
		<tr>
			<td>name_pt</td>
			<td>The shortened Portuguese name for an Industry.</td>
		</tr>
		<tr>
			<td>desc_pt</td>
			<td>The longer Portuguese name for an Industry.</td>
		</tr>
		<tr>
			<td>keywords_en</td>
			<td>Comma separated Portuguese keywords that help searching.</td>
		</tr>
		<tr>
			<td>gender_pt</td>
			<td>The Portuguese gender for an Industry.</td>
		</tr>
		<tr>
			<td>plural_pt</td>
			<td>Whether an Industry name is plural in Portuguese.</td>
		</tr>
		<tr>
			<td>article_pt</td>
			<td>Whether the Portuguese name requires an article when conjugated in a sentence.</td>
		</tr>
		<tr>
			<td>color</td>
			<td>The DataViva generated color to represent this Industry.</td>
		</tr>
	</tbody>
</table>

##<a name="attrscbo" href="#wiki-attrscbo">#</a> Occupations
> **MySQL Table:** attrs_cbo

Occupations in **DataViva** are categorized using the [Classificação Brasileira de Ocupações](http://www.mtecbo.gov.br/cbosite/pages/home.jsf), or "CBO".

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>The main ID used site-wide, matching "cbo_id" in the various data tables.</td>
		</tr>
		<tr>
			<td>name_en</td>
			<td>The shortened English name for an Occupation.</td>
		</tr>
		<tr>
			<td>desc_en</td>
			<td>The longer English name for an Occupation.</td>
		</tr>
		<tr>
			<td>keywords_en</td>
			<td>Comma separated English keywords that help searching.</td>
		</tr>
		<tr>
			<td>name_pt</td>
			<td>The shortened Portuguese name for an Occupation.</td>
		</tr>
		<tr>
			<td>desc_pt</td>
			<td>The longer Portuguese name for an Occupation, directly corresponding to their CBO name.</td>
		</tr>
		<tr>
			<td>keywords_en</td>
			<td>Comma separated Portuguese keywords that help searching.</td>
		</tr>
		<tr>
			<td>gender_pt</td>
			<td>The Portuguese gender for an Occupation.</td>
		</tr>
		<tr>
			<td>plural_pt</td>
			<td>Whether an Occupation name is plural in Portuguese.</td>
		</tr>
		<tr>
			<td>article_pt</td>
			<td>Whether the Portuguese name requires an article when conjugated in a sentence.</td>
		</tr>
		<tr>
			<td>color</td>
			<td>The DataViva generated color to represent this Occupation.</td>
		</tr>
	</tbody>
</table>

##<a name="attrshs" href="#wiki-attrshs">#</a> Products
> **MySQL Table:** attrs_hs

Products in **DataViva** are categorized using the [Harmonized System](http://www.wcoomd.org/en/topics/nomenclature/instrument-and-tools/hs-online.aspx), or "HS".

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>The main ID used site-wide, matching "hs_id" in the various data tables.</td>
		</tr>
		<tr>
			<td>name_en</td>
			<td>The shortened English name for a Product.</td>
		</tr>
		<tr>
			<td>desc_en</td>
			<td>The longer English name for a Product.</td>
		</tr>
		<tr>
			<td>keywords_en</td>
			<td>Comma separated English keywords that help searching.</td>
		</tr>
		<tr>
			<td>name_pt</td>
			<td>The shortened Portuguese name for a Product.</td>
		</tr>
		<tr>
			<td>desc_pt</td>
			<td>The longer Portuguese name for a Product, directly corresponding to their CBO name.</td>
		</tr>
		<tr>
			<td>keywords_en</td>
			<td>Comma separated Portuguese keywords that help searching.</td>
		</tr>
		<tr>
			<td>gender_pt</td>
			<td>The Portuguese gender for a Product.</td>
		</tr>
		<tr>
			<td>plural_pt</td>
			<td>Whether a Product name is plural in Portuguese.</td>
		</tr>
		<tr>
			<td>article_pt</td>
			<td>Whether the Portuguese name requires an article when conjugated in a sentence.</td>
		</tr>
		<tr>
			<td>color</td>
			<td>The DataViva generated color to represent this Product.</td>
		</tr>
	</tbody>
</table>

###<a name="attrswld" href="#wiki-attrswld">#</a> Trade Partners
> **MySQL Table:** attrs_wld

In **DataViva**, the first 2 digits of a Trade Partner's ID represent it's continent, while the last 3 digits correspond to their 3-digit [ISO](http://www.iso.org/iso/home/standards.htm) code.

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>The main ID used site-wide, matching "wld_id" in the various data tables.</td>
		</tr>
		<tr>
			<td>id_2char</td>
			<td>ISO 2-digit code</td>
		</tr>
		<tr>
			<td>id_3char</td>
			<td>ISO 3-digit code</td>
		</tr>
		<tr>
			<td>id_num</td>
			<td>ISO numeric code</td>
		</tr>
		<tr>
			<td>id_mdic</td>
			<td>MDIC ID used for matching SECEX data.</td>
		</tr>
		<tr>
			<td>name_en</td>
			<td>The English name for a Trade Partner.</td>
		</tr>
		<tr>
			<td>name_pt</td>
			<td>The Portuguese name for a Trade Partner.</td>
		</tr>
		<tr>
			<td>gender_pt</td>
			<td>The Portuguese gender for a Trade Partner.</td>
		</tr>
		<tr>
			<td>plural_pt</td>
			<td>Whether a Trade Partner name is plural in Portuguese.</td>
		</tr>
		<tr>
			<td>article_pt</td>
			<td>Whether the Portuguese name requires an article when conjugated in a sentence.</td>
		</tr>
		<tr>
			<td>color</td>
			<td>The DataViva generated color to represent this Trade Partner.</td>
		</tr>
	</tbody>
</table>

#<a name="data" href="#wiki-data">#</a> Data Tables
Each disaggregate data table has different combinations of keys, calculations, and aggregations. These following charts show which variables are present in each table.

##<a name="rais" href="#wiki-rais">#</a> RAIS

###Base Values
The following variables are available in every RAIS table.

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>wage</td>
			<td>Total Monthly Wages, in Brazilian Reals</td>
		</tr>
		<tr>
			<td>num_emp</td>
			<td>Total Number of Employees</td>
		</tr>
		<tr>
			<td>wage_avg</td>
			<td>Average Monthly Wage per Employee (wage/num_emp)</td>
		</tr>
		<tr>
			<td>num_est</td>
			<td>Total Number of Establishments</td>
		</tr>
		<tr>
			<td>num_emp_est</td>
			<td>Average Number of Employees per Establishment (num_emp/num_est)</td>
		</tr>
		<tr>
			<td>wage_growth_val</td>
			<td>1-Year Wage Growth Value</td>
		</tr>
		<tr>
			<td>wage_growth_val_5</td>
			<td>5-Year Wage Growth Value</td>
		</tr>
		<tr>
			<td>wage_growth_pct</td>
			<td>1-Year Wage Growth Percentage</td>
		</tr>
		<tr>
			<td>wage_growth_pct_5</td>
			<td>5-Year Wage Growth Percentage</td>
		</tr>
		<tr>
			<td>num_emp_growth_val</td>
			<td>1-Year Employee Growth Value</td>
		</tr>
		<tr>
			<td>num_emp_growth_val_5</td>
			<td>5-Year Employee Growth Value</td>
		</tr>
		<tr>
			<td>num_emp_growth_pct</td>
			<td>1-Year Employee Growth Percentage</td>
		</tr>
		<tr>
			<td>num_emp_growth_pct_5</td>
			<td>5-Year Employee Growth Percentage</td>
		</tr>
	</tbody>
</table>

###Disaggregate Keys
<table>
	<thead>
		<th>table</th>
		<th>year</th>
		<th>bra_id</th>
		<th>isic_id</th>
		<th>cbo_id</th>
	</thead>
	<tbody>
		<tr>
			<td>rais_ybio</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_ybi</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_ybo</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_yio</td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_yb</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yi</td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yo</td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
		</tr>
	</tbody>
</table>

###Calculations
<table>
	<thead>
		<th>table</th>
		<th>rca</th>
		<th>distance</th>
		<th>opp_gain</th>
		<th>required</th>
		<th>importance</th>
		<th>isic_diversity</th>
		<th>isic_diversity_eff</th>
		<th>cbo_diversity</th>
		<th>cbo_diversity_eff</th>
	</thead>
	<tbody>
		<tr>
			<td>rais_ybio</td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_ybi</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_ybo</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yio</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yb</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yi</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_yo</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
		</tr>
	</tbody>
</table>

##<a name="secex" href="#wiki-secex">#</a> SECEX

###Base Values
The following variables are available in every SECEX table.

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>val_usd</td>
			<td>Total Export Value, in US Dollars</td>
		</tr>
		<tr>
			<td>val_usd_growth_val</td>
			<td>1-Year Export Growth Value</td>
		</tr>
		<tr>
			<td>val_usd_growth_val_5</td>
			<td>5-Year Export Growth Value</td>
		</tr>
		<tr>
			<td>val_usd_growth_pct</td>
			<td>1-Year Export Growth Percentage</td>
		</tr>
		<tr>
			<td>val_usd_growth_pct_5</td>
			<td>5-Year Export Growth Percentage</td>
		</tr>
	</tbody>
</table>

###Disaggregate Keys
<table>
	<thead>
		<th>table</th>
		<th>year</th>
		<th>bra_id</th>
		<th>hs_id</th>
		<th>wld_id</th>
	</thead>
	<tbody>
		<tr>
			<td>rais_ybpw</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_ybp</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_ybw</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_ypw</td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_yb</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yp</td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yw</td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
		</tr>
	</tbody>
</table>

###Calculations
<table>
	<thead>
		<th>table</th>
		<th>rca</th>
		<th>rca_wld</th>
		<th>distance</th>
		<th>distance_wld</th>
		<th>opp_gain</th>
		<th>opp_gain_wld</th>
		<th>eci</th>
		<th>pci</th>
		<th>hs_diversity</th>
		<th>hs_diversity_eff</th>
		<th>wld_diversity</th>
		<th>wld_diversity_eff</th>
	</thead>
	<tbody>
		<tr>
			<td>rais_ybpw</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_ybp</td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_ybw</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_ypw</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
		</tr>
		<tr>
			<td>rais_yb</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_yp</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
		</tr>
		<tr>
			<td>rais_yw</td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td style="background-color:#33cc33"></td>
			<td style="background-color:#33cc33"></td>
			<td></td>
			<td></td>
		</tr>
	</tbody>
</table>