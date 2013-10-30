The **DataViva** database uses a series of relational disaggregate MySQL tables to reduce redundancy and improve data query time.

##<a name="attrs" href="#wiki-attrs">#</a> Attribute Tables
Each data point often has multiple indexes that may correspond to locations, occupations, and so on. The data tables for those data points store small **VARCHAR** values as indexes that are Foreign Keys to an appropriate attribute table.

###<a name="bra" href="#wiki-bra">#</a> Brazilian Locations
There are 4 tables that store data regarding Brazilian Locations.

####<a name="attrsbra" href="#wiki-attrsbra">#</a> General Attributes
> **Table Name:** attrs_bra

<table>
	<thead>
		<th>Key</th>
		<th>Description</th>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>The main ID used site-wide for Brazilian Locations. Matches "bra_id" in the various data tables.<sup>1</sup></td>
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

<font color="#888">*<sup>1</sup> This is a custom nested ID structure developed for **DataViva**. Each 2 digits represent a different level of nesting: State, Mesoregion, Microregion, Municipality. In addition, Minas Gerais has planning regions that use the following format: mgplr##*</font>