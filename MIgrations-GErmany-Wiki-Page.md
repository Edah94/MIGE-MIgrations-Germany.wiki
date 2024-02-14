## Welcome to the MIGE-MIgrations-Germany wiki!
## Overview

**Acronym:** **MIGE**\
**Title:** **MI**gration **GE**rmany\
**Start/end:** 01.11.2022/16.02.2023\
**Project Leaders:**\ Edah Sahinovic and Martin Stobbelaar\
**Supervisors:**\ Manfred Mittlböck and Eva-Maria Steinbacher

The MIGE project has been created to show inner and outer country migration of Germany as well as the changes in population numbers followed by (permanent) migrations. With the use of an ArcGIS Dashboard as an online platform, open-source data on migration and population indicators are visualized. The project aims at incorporating a high degree of standardisation to ease the cross-platform transfer of data. Relevant project documentation will be saved on the GitLab repository for public use.

# Background

<span dir="">The study of migration in Germany has gained importance in recent decades, as the country has faced various challenges and opportunities associated with immigration. Germany has a long history of immigration, dating back to the post-World War II period when guest workers were recruited to address labor shortages.</span>
<span dir=""> "**MIGE**" attempts to investigate the migration processes within Germany, and gains insights about the challenges and opportunities of immigration, as well as the role that migration can play in shaping the future of Germany and beyond.</span>

# Work Packages

This is the overview of the work packages of the **MIGE** project:

![Work_packages](https://github.com/Edah94/MIGE-MIgrations-Germany/assets/92268344/1ee2394f-a9c3-4932-9b31-3b4f313e0bf1)


## WP1 - Project Management

This first work package focusses on the organisational part of the project. All documents and information's regarding the management of the project (like time sheets etc.) can be found in the folder [project management.](https://git.sbg.ac.at/s1081994/ip-gpm/-/tree/main/project_management "Project Management ")

## WP2 - Data Acquisition

<span dir="">Data sources for MIGE include population migration, population per administrative unit and natural growth. These are base indicators collected by statistical agencies. The project goals include representation of migrations and their effect on demographic balance of the federal states of Germany, </span>a total of 5 datasets were identified:

<table>
<tr>
<td>

**<span dir="">Dataset</span>**
</td>
<td>

**<span dir="">Format</span>**
</td>
<td>

**<span dir="">URL source</span>**
</td>
</tr>
<tr>
<td>

<span dir="">Nomenclature of territorial units for statistics (NUTS)</span>
</td>
<td>

<span dir="">Shapefile</span>
</td>
<td>

<span dir="">https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/administrative-units-statistical-units/nuts#main-content</span>
</td>
</tr>
<tr>
<td>

<span dir="">Migration between the federal states of Germany</span>
</td>
<td>

<span dir="">Spreadsheet</span>
</td>
<td>

<span dir="">https://www-genesis.destatis.de/genesis/online?operation=table&code=12711-0022&bypass=true&levelindex=1&levelid=1673348732948#abreadcrumb</span>
</td>
</tr>
<tr>
<td>

<span dir="">Migrations between Germany and abroad</span>
</td>
<td>

<span dir="">Spreadsheet</span>
</td>
<td>

<span dir="">https://www-genesis.destatis.de/genesis/online?operation=table&code=12711-0009&bypass=true&levelindex=0&levelid=1673345237634#abreadcrumb</span>
</td>
</tr>
<tr>
<td>

<span dir="">Natural growth, migration balance</span>
</td>
<td>

<span dir="">Spreadsheet</span>
</td>
<td>

<span dir="">https://ec.europa.eu/eurostat/databrowser/view/DEMO_R_GIND3__custom_4611398/default/table?lang=de</span>
</td>
</tr>
<tr>
<td>

<span dir="">EU population</span>
</td>
<td>

<span dir="">Spreadsheet</span>
</td>
<td>

<span dir="">https://ec.europa.eu/eurostat/databrowser/view/tps00001/default/table?lang=en</span>
</td>
</tr>
</table>

## WP3 - Data Processing

<span dir="">Before conjoining the spreadsheets, preprocessing steps were undertaken in order to best fit the dataset schema necessary for the dashboards. Therefore, for the ArcGIS Dashboards representation spreadsheets need to be merged within the shapefiles while for the ArcGIS Insights these two formats are imported separately and subsequently related within the software to create a new dataset representation. Excel was used to manually refine the spreadsheets.</span>

<span dir="">For easier overview of (pre)processing steps of initial data sources, their relations and visualization software, </span>the figure down below displays a simplified workflow from data to presentation tier.

![image](https://github.com/Edah94/MIGE-MIgrations-Germany/assets/92268344/ab9e6455-8dab-4245-98de-0b91a3cfadd7)

## WP4 - Dashboard Development

### SDI Architecture:

<span dir="">The projects spatial data infrastructure is build within the ESRI ecosystem. As a single ecosystem ensures unhindered interoperability between its components and provides resourceful documentation for each part of the architecture, ESRI makes the most sense. In the figure below, the architecture pipeline is depicted in detail, starting from the identification of datasets which undergo various transformations before being visualized using tools such as ArcGIS Dashboards and Insights.</span>![image](uploads/d8300230262adc03050b3002779248cb/image.png)

#### <span dir="">Data Integration and Implementation into the PostgreSQL</span>

<span dir="">After the preprocessing steps of each identified dataset is done outside the ESRI ecosystem, next step is importing and integrating the data within the ArcGIS Pro. Datasets such as _intercountry_movements_ and _population_change_ shapefiles are derivates of first most identified spatial and non-spatial datasets that were integrated in aforementioned software via the _Add Join_ function. One-to-many joins were executed by a </span>[<span dir="">python </span>](https://git.sbg.ac.at/s1081994/ip-gpm/-/blob/main/Python/merge_data.py "Python")<span dir="">script that imports and joins respective data into a new dataset.</span> <span dir="">These joined datasets were imported into the PostgreSQL database by using the _Feature Class to Feature Class_ tool with _PG_GEOMETRY_ as a configuration keyword to ensure the PostGIS spatial functions on the data.</span>

<span dir="">Following figure depicts the merging of seven datasets via ArcGIS Pro has resulted into three finished datasets that have furtherly been imported into PostgreSQL database.</span>

![image](https://github.com/Edah94/MIGE-MIgrations-Germany/assets/92268344/bd7f87e8-a686-4a7a-a4bd-3c84225fddaf)

#### <span dir="">Publishing Geoservices to the ESRI Geoportal Server</span>

<span dir="">These newly derived datasets stored in the PostgreSQL database are then pushed furtherly to the ESRI Geoportal Server via ArcGIS Pro as Web Feature Services (WFS) by sharing it as a web layer. During the publishing process, various properties of the web services were configured such as name, type of services, their constraints, operations etc. These map services then were furtherly visually configured in ArcGIS Enterprise before using them in the presentation tier.</span>

### Dashboard <span dir="">visualization</span>

<span dir="">With the services running on the geoportal, the data was added to webmaps to create a visualization for the final dashboard</span>. The dashboards then were created with ArcGIS Dashboards. The finished dashboards can be found here: \
[Intercountry migration](https://zgis.maps.arcgis.com/apps/dashboards/8531c6072efd44d693cb6adf94d22a0f)\
[Intracountry migration](https://zgis.maps.arcgis.com/apps/dashboards/ef063fb62d44403c8f42003e72be4b26)\
[Population change](https://geoportal22s.zgis.at/portal/apps/insights/index.html#/edit/5fb578e5eff44d779b28178f05989774)

# Metadata

<span dir="">For the metadata creation, the inbuilt functions in ArcGIS Pro were used. For the datasets with NUTS administrative borders as a basis, metadata is available on Eurostat and could be downloaded as a XML file which then is imported into ArcGIS Pro (metadata style has to be set to ISO 19139 in the settings).</span>

<span dir="">Depending on the dataset, the imported XML file was edited accordingly. For the data downloaded from destatis, no metadata could be found, so it was added manually describing it as accurate as possible, using ArcGIS Pro. For the other datasets, the relevant sections of the metadata could be copied and altered for the purpose of the new dataset. After editing the Metadata for each section, it was exported to a XML file (with ISO 19139 style) and to a HTML file which then can easily be transferred to a PDF report.</span>