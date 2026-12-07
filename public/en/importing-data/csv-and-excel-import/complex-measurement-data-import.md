# Complex Measurement Data Import

## Quick Guide

## Purpose

A complex data type is characterized by data stored on two or more levels: one **master record** per test (e.g. the overall results of a Particle size distribution test, data type _(G1) PSD_) and a **sub-table** of related measurements attached to each master record (e.g. particle size and % passing). Data import accordingly occurs in two steps: one for the master records, and one for the sub-table rows.

This is a quick reference to the full guide [_Importing complex data types in GeoDin_](complex-measurement-data-import.md#complete-guide), which explains each step with a worked example and screenshots.

## The import process at a glance

The diagram below shows the import for the data type _(G1) PSD_ (Particle size distribution) of the object type G1 - Location. Data is imported by means of two tables - _Master table_ and _sievings_ - for the master records and the sub-tables respectively. Step 1 imports the master table, one master record per row. Step 2 imports the sub-table rows: each row is attached to the master record with the same _Monitoring point ID_.

<figure><img src="../../.gitbook/assets/Tab 1 widget.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Important: the measurement points must already exist in the GeoDin database**, e.g. samples from a previous import or, depending on the data type, other objects such as locations. The import only attaches data to existing measurement points; it does not create them. For importing samples, see the section [_Batch import workflow (General > Samples > Measurements)_](https://docs.geodin.com/importing-data/import#batch-import-workflow-general-greater-than-samples-greater-than-measurements) in the GeoDin documentation.
{% endhint %}

## The import file

The data can be arranged in two ways. In both, every row carries a key column with the identifier of the measurement point which is used by GeoDin to identify separate data rows (for samples, _Monitoring point ID_).

{% tabs %}
{% tab title="Two separate tables" %}
Two worksheets in an Excel workbook, or two CSV/text files:

* **Master table:** one row per master record, with the key column (Monitoring point ID) and the parameters of the master data records. If a measurement point has several master records (several tests, distinguished by their offset), both tables (Master and Sub-tables) also need an _Offset_ column; see the section [_Several tests on one sample_](complex-measurement-data-import.md#several-tests-on-one-sample) in the full guide.
* **Sub-tables:** one row per sub-table row, with the key column (Monitoring point ID) and the sub-table parameters. Each value of the measurement point appears typically several times, one for each row of a sub-table.
{% endtab %}

{% tab title="One combined table" %}
Master and sub-table columns side by side. For each measurement point, one row with the master values is followed by its sub-table rows; each row fills only its own part, and the key column is filled in every row.

The import still runs in two steps, both from the same table. For an example and more details, see the section [_Alternative: master and sub-table rows in one table_](complex-measurement-data-import.md#several-tests-on-one-sample) in the full guide.
{% endtab %}
{% endtabs %}

## Workflow

In the _Objects_ tree, select the query under _Measurement points_ that holds the measurement points (for samples, e.g. _(G1) Samples_) and start _Import measurement data_ from the _Methods_ panel or the right-click menu. The wizard has four steps, worked through from left to right. The import is run twice; only a few settings differ between the two runs.

{% stepper %}
{% step %}
## Data source

**Step 1: importing the master records**

Open the file and select the master table in _Tables_. Leave _First row contains column names_ checked; set the _Date format_ if the table contains dates.

**Step 2: importing the sub-table rows**

Select the file or worksheet where the sub-table data are stored.
{% endstep %}

{% step %}
## Measurement point assignment

**Step 1: importing the master records**

Select the key column in _Data source_ and click _Automatically link_ (or pair the entries by drag and drop). Check the _Links_ list.

**Step 2: importing the sub-table rows**

Same as step 1.
{% endstep %}

{% step %}
## Parameter links

**Step 1: importing the master records**

In _Data type_, select the master data type (e.g. _(G1) PSD_). Click _Automatically link_ and check the _Links_ list (parameter, unit, factor).

**Step 2: importing the sub-table rows**

In _Data type_, select the sub-table (e.g. _(G1) PSD **> Measurement data** PS_). Click _Automatically link_. An _Offset_ column, if present, stays unlinked.
{% endstep %}

{% step %}
## Import

**Step 1: importing the master records**

Check the colored preview (_Show legend_) and _Summary/Execution_ (_New data records_). Click _Perform import_ and confirm.

**Step 2: importing the sub-table rows**

Check the _Master record_ column: it shows the master record each row is attached to. Then _Perform import_ and confirm.
{% endstep %}
{% endstepper %}

The order matters: sub-table rows can only be attached to master records that already exist.

## Checking the result

Open _Measurement data_ on the same query and expand a few master records with **+**: their sub-tables now contain the imported rows. If _Measurement data_ was already open during the import, click _Load again_ in its toolbar to show the new data.

## Key rules

* Import the master records first, then the sub-table rows.
* Rows whose key matches no existing measurement point are skipped.
* Import the master table only once; importing it again creates duplicate master records, and the sub-table rows can then no longer be attached unambiguously.

***

## Complete Guide

## Introduction

This guide shows how to import measurement data for complex data types in GeoDin, using the method _Import measurement data_ with a tabular Excel file. It follows the same path as the video "Importing complex measurement data into GeoDin": first it explains what a complex data type is and how the example data is organized, then it describes the import step by step.

The worked example is the Particle Size Distribution data type _(G1) PSD_, which is supplied with the object type _(G1) Location_ (hereinafter referred to as G1). Data is imported in two steps: first the test results (the master records), then the sieving data that belong to them.

## What is a complex data type?

A "complex" data type is characterized by measurement data organized on two or more levels:

* **A main table**, displaying one row per record. Typically, this is the overall result of a geotechnical test.
* **Sub-tables** attached to these rows and displaying additional data, typically a series of measurements behind the final geotechnical results.

![Measurement data, tab (G1) PSD: a master record expanded, with its Measurement data PS rows](<../../.gitbook/assets/Figure 01.jpeg>)

In the example below, we will use the Data Type _(G1) PSD_ (Particle Size Distribution) of the object type _(G1) Location_ (a similar data type exists for the object type _Geotechnical investigation EN ISO 22475 (2018)_, called _(G) Particle size distribution_).

In the Measurement Data table of _(G1) PSD_ there is one main row for each test, which we call the **master record**. In this row are recorded the sample depth, the percentages of fines, clay, silt and sand, and the characteristic diameters such as D10, D50 and D60.

The **sub-table** (_Measurement data PS_), which can be expanded by pressing the "+" symbol, holds the original sieving data behind these results: for each sieve, the _Particle size_ \[mm] and the _% passing_ \[%].

In short, the full data of a complex data type always comes in pairs: a master record and the rows of related measurements attached to it. The import of this data into GeoDin likewise occurs in two steps:

* **Step 1** – import the master records.
* **Step 2** – import the measurement data for the sub-tables attached to the master records.

![PSD as a complex data type: workbook sheets and where they land](<../../.gitbook/assets/Diagram - PSD as a complex data type.png>)

In the import file used in the example below, the sheet "1 - Master" fills the master records (step 1) and the sheet "2 - Sievings" fills the sub-tables beneath them (step 2).

> **N.B.:** A master record may also have no sub-table rows containing data. When expanded, the sub-table then shows "`<No data to display>`".

![Measurement data: master record AE-BH-14A : 5 expanded, its sub-table Measurement data PS shows \<No data to display>](<../../.gitbook/assets/Figure 02.png>)

## Measurement Points

_(G1) PSD_ is a **sample-based** data type: the test is carried out on a sample, so its results are always stored with reference to a sample. In _Measurement data_, the sample is identified by the field _Monitoring point ID_. It contains the borehole name, the sample reference and the recovery depth range of the sample, for example AE-BH-01 : 2 (0.5 - 0.95m). The same identifier is used in the import file, where it identifies the sample to which each row belongs.

![The Monitoring point ID in Measurement data and its three components: borehole name (AE-BH-01), sample reference (2) and recovery depth range (0.50 - 0.95m).](<../../.gitbook/assets/Figure 03.png>)

To each sample, a Measurement Point is assigned by GeoDin. All resulting measurement points are listed in the _Objects_ tree under _Measurement points_, in the query _(G1) Samples_:

![The query (G1) Samples under Measurement points (object list shortened). Hovering over it shows the number of measurement points it holds, here 186.](<../../.gitbook/assets/Figure 04.png>)

{% hint style="warning" %}
**Important: the samples must already exist in the GeoDin database.** The import of PSD measurement data requires that the samples have been imported or entered beforehand. The import only attaches test data to existing measurement points; it does not create samples, and rows whose _Monitoring point ID_ matches no sample are skipped. For importing samples, see the section [_Batch import workflow (General > Samples > Measurements)_](https://docs.geodin.com/importing-data/import#batch-import-workflow-general-greater-than-samples-greater-than-measurements) in the GeoDin documentation.
{% endhint %}

> **N.B.: Not all complex data types are sample-based:** _(G1) PAC_ (Packer test) and _(AGS) SC&#x50;_&#x54; (Static Cone Penetration Test) are instances of data types attached to an Object (_Location, Filter_). In this case GeoDin creates a Measurement Point for every object.

## The import workbook

Measurement data can be imported from a wide range of file formats: Excel workbooks (XLS, XLSX), text files (CSV, TXT/ASCII), Access databases (MDB, ACCDB) and shapefiles (SHP).

In general, the import needs two tables: one with the master records and one with the sub-table rows, both containing the _Monitoring point ID_. In an Excel workbook these are two worksheets; with CSV or text files, which hold a single table each, two files. In the example, the data is prepared in the workbook "_PSD and sievings.xlsx_", with the worksheets "_1 - Master_" and "_2 - Sievings_". Master records and sub-table rows can also be kept in one combined table (see [_Alternative: master and sub-table rows in one table_](complex-measurement-data-import.md#alternative-master-and-sub-table-rows-in-one-table), in the appendix).

### Sheet 1 - Master Records

Each row corresponds to one master record. The first column, _Monitoring point ID_, identifies the sample, just like the field of the same name in GeoDin. The other columns are the parameters of the PSD data type.

The column headers are the parameters' _Long name_ followed by the unit in square brackets (for example Depth \[m] or D10 \[mm]). This lets GeoDin link the columns automatically and read the units. The short database field names (for example PFINES or C\_U) would work as well.

![Sheet "1 - Master": one row per master record, the Monitoring point ID in the first column, parameter names with units as headers.](<../../.gitbook/assets/Figure 05.jpeg>)

### Sheet 2 - Sub-table data (sievings)

The _Monitoring point ID_ comes first again. This time each sample appears several times: once for every sieve, with its particle size and percentage passing. Together, these rows make up the sub-table of each master record.

![Sheet "2 - Sievings": all rows with the same Monitoring point ID form the sub-table of that sample (here the first three samples).](<../../.gitbook/assets/Figure 06.png>)

## Step 1: importing the master records

As explained above, the import runs in two steps. In step 1 the master records are imported from the master table (in the example the sheet "1 - Master"). In step 2 the sub-table rows are imported from their own table (in the example "2 - Sievings"). The order matters: sieving rows can only be attached to a master record that already exists.

### Starting the import

In the _Objects_ tree, go to _Measurement points_ and select the query _(G1) Samples_. Then start _Import measurement data_, either in the _Methods_ panel or with a right-click on the query.

![The query (G1) Samples and the method Import measurement data in the Methods panel.](<../../.gitbook/assets/Figure 07.png>)

This opens the import wizard, whose four steps are worked through from left to right: _Data source_, _Measurement point assignment_, _Parameter links_ and _Import_.

![The Import measurement data wizard and its four steps, worked through from left to right: 1 Data source, 2 Measurement point assignment, 3 Parameter links, 4 Import.](<../../.gitbook/assets/Figure 08.png>)

### Data source: choosing the file and the sheet

The first step defines where the data comes from.

{% stepper %}
{% step %}
#### Open the Excel workbook

Click the folder icon next to the file field and open the Excel workbook.
{% endstep %}

{% step %}
#### Select the master sheet

In _Tables_, select the sheet with the master records (in the example "1 - Master"). The list shows all sheets of the workbook.
{% endstep %}

{% step %}
#### Use the header row as column names

Leave _First row contains column names_ checked, so that the header row is used for the column names.
{% endstep %}

{% step %}
#### Set the date format if needed

The _Date format_ must match the way dates are written in the import table. If the table contains date columns, choose the matching format here. The PSD table has no date column, so the setting does not matter in this example.
{% endstep %}

{% step %}
#### Check the preview

Check the preview: one row per sample, with the _Monitoring point ID_ in the first column.
{% endstep %}
{% endstepper %}

![Sheet "1 - Master" selected, with the preview of the master rows.](<../../.gitbook/assets/Figure 09.jpeg>)

### Measurement point assignment: which row belongs to which sample

This step establishes the correspondence between the measurement points stored in the GeoDin database and the identifiers in the import table. This is where the _Monitoring point ID_ column comes into play.

{% stepper %}
{% step %}
#### Select the source column

In _Data source_, select the table column where you stored the _Monitoring point IDs_.
{% endstep %}

{% step %}
#### Link identifiers automatically

If the identifiers in the file have a format similar to the one GeoDin uses, click _Automatically link_: GeoDin pairs them automatically.
{% endstep %}

{% step %}
#### Check the links

Check the _Links_ list: each row pairs a _Measurement point_ in GeoDin with an identifier from the file. In the example, all 35 rows are linked.
{% endstep %}

{% step %}
#### Alternatively, create links manually

Pair the entries of the lists _Measurement points_ and _Data source_ by drag-and-drop. The links can then be saved in a configuration file with _Save configuration_ and reused for later imports with _Load configuration_.
{% endstep %}
{% endstepper %}

![Measurement point assignment step after Automatically link (all 35 rows paired with a sample).](<../../.gitbook/assets/Figure 10.jpeg>)

### Parameter links: where the data goes

This step defines which GeoDin data type is targeted by the import, and which parameters correspond to the columns of the import table.

Open the _Data type_ list. For a complex data type, two separate entries will be shown: the master data type (here _(G1) PSD_) and its sub-table (here _(G1) PSD > Measurement data PS_).

![The Data type list offers the master data type and its sub-table (enlarged at the bottom right).](<../../.gitbook/assets/Figure 11.jpeg>)

{% stepper %}
{% step %}
#### Select the master data type

For step 1, select _(G1) PSD_.
{% endstep %}

{% step %}
#### Link matching parameters automatically

If the column headers match GeoDin's parameter names, click _Automatically link_, and GeoDin links all relevant parameters on its own.
{% endstep %}

{% step %}
#### Check the parameter links

Check the _Links_ list. For each link it shows _Parameter_, _Database field name_, _Database unit_, the _Data source_ column, its _Unit_ and the _Factor_. The units from the column headers appear in _Unit_; the factor is 1.
{% endstep %}
{% endstepper %}

Parameters without a column in the file, such as _Remarks_, stay in the left list. The _Monitoring point ID_ column stays unlinked in the _Data source_ list, because it was already used in the previous step. If a column is not linked automatically, select the parameter on the left and the column in _Data source_, and pair them by hand by drag and drop.

![Links for (G1) PSD with database field names, units and factors.](<../../.gitbook/assets/Figure 12.jpeg>)

### Import: checking and running the import

The last step shows a preview of the data to be imported. Each cell is colored according to its import status, i.e. how it will be handled during the import; _Show legend_ explains the colors. _Summary/Execution_ shows how many data records will be imported (in the example: _New data records: 35_).

Click _Perform import_ and confirm to proceed.

![Import step: preview, data record options and New data records: 35.](<../../.gitbook/assets/Figure 13.jpeg>)

![Protocol of the master import and the message "Data import completed."](<../../.gitbook/assets/Figure 14.jpeg>)

The master records are now imported (35 in the example).

## Step 2: importing the sieving data

### Data source and measurement point assignment

{% stepper %}
{% step %}
#### Start the import again

Start _Import measurement data_ again on the query _(G1) Samples_.
{% endstep %}

{% step %}
#### Select the sub-table sheet

On _Data source_, open the same workbook, but this time select the sheet with the sub-table rows (in the example "2 - Sievings"). The preview now shows several rows per sample.
{% endstep %}

{% step %}
#### Link the measurement points

On _Measurement point assignment_, select _Monitoring point ID_ and click _Automatically link_, as in step 1.
{% endstep %}
{% endstepper %}

![Sheet "2 - Sievings" selected: several rows per Monitoring point.](<../../.gitbook/assets/Figure 15.jpeg>)

### Parameter links: choosing the sub-table

This is the decisive choice of step 2. In _Data type_, make sure to select _(G1) PSD > Measurement data PS_, the sub-table, and not the master data type. Then click _Automatically link_.

In our example two parameters are linked:

| Parameter     | Database field name | Data source   | Unit |
| ------------- | ------------------- | ------------- | ---- |
| % passing     | PERCP               | % passing     | %    |
| Particle size | PSZ                 | Particle size | mm   |

The _Monitoring point ID_ column again stays unlinked, since it was used in the previous step.

### Import: the Master record column

On the _Import_ step, notice the new column _Master record_ next to _Measurement point_. It shows the master record from step 1 that each sieving row will be attached to, identified by its offset and depth, for example "Offset: 0 cm; Depth: 3.00 m".

![Import step for the sub-table: the Master record column shows where each row is attached; New data records: 457.](<../../.gitbook/assets/Figure 16.jpeg>)

Several PSD tests can be performed on the same sample, at different depths described by the offset. They are recorded as master records with the same _Monitoring point ID_ and different offsets. In this case, the worksheet with the sub-table data needs an additional _Offset_ column, so that each row is attached to the correct master record. The example has one test per sample; see [_Several tests on one sample_](complex-measurement-data-import.md#several-tests-on-one-sample) in the appendix for an example layout.

As in step 1, each cell of the preview is colored according to its import status, and _Summary/Execution_ shows how many data records will be imported (in the example: _New data records: 457_).

Click _Perform import_ and confirm to proceed.

![Protocol of the sub-table import](<../../.gitbook/assets/Figure 17.jpeg>)

Step 2 is complete.

## Checking the result

To check the import, open _Measurement data_ on the query _(G1) Samples_ and expand a few master records with **+**: their sub-tables now contain the imported rows.

![Measurement data, tab (G1) PSD, after both steps: the sieving rows sit under their master records.](<../../.gitbook/assets/Figure 18.jpeg>)

> **Tip:** If _Measurement data_ was already open during the import, click _Load again_ in its toolbar to show the new data.

## Appendix: reference details

### Several tests on one sample

Internal note: We're having trouble displaying multiple sievings for a single sample in a layout as a graph. We would need a bug report or feature request for this.

Several PSD tests can be performed on the same sample, at different depths described by the _Offset_. They are recorded as master records with the same _Monitoring point ID_ and different offsets. In that case, add a column Offset \[cm] to the sieve sheet as well. During step 2, GeoDin uses it to attach each sieve row to the master record with the same sample and the same offset.

Example (illustration, not part of the example file): two tests on sample AE-BH-01 : 2.

Master sheet:

| Monitoring point ID        | Offset \[cm] | Depth \[m] | % fines \[%] | … |
| -------------------------- | ------------ | ---------- | ------------ | - |
| AE-BH-01 : 2 (0.5 - 0.95m) | 0            | 0.5        | 15.6         | … |
| AE-BH-01 : 2 (0.5 - 0.95m) | 30           | 0.8        | 21.0         | … |

Sieve sheet:

| Monitoring point ID        | Offset \[cm] | Particle size \[mm] | % passing \[%] |
| -------------------------- | ------------ | ------------------- | -------------- |
| AE-BH-01 : 2 (0.5 - 0.95m) | 0            | 0.063               | 15.6           |
| AE-BH-01 : 2 (0.5 - 0.95m) | 0            | 0.15                | 52.8           |
| …                          | …            | …                   | …              |
| AE-BH-01 : 2 (0.5 - 0.95m) | 30           | 0.063               | 21.0           |
| AE-BH-01 : 2 (0.5 - 0.95m) | 30           | 0.15                | 58.4           |

On _Parameter links_, the Offset \[cm] column of the sieve sheet is not linked to a parameter; it stays in the _Data source_ list. That is correct: GeoDin uses it only to find the right master record, as the _Master record_ column in the _Import_ preview shows. Without it, GeoDin cannot decide which master record a sieve row belongs to, and the sieve rows of that sample are not imported.

![Import step for the sieve sheet with an Offset column. The Master record column shows that the sieve rows of AE-BH-01 : 2 go to two different master records: Offset 0 cm, Depth 0.50 m (blue) and Offset 30 cm, Depth 0.80 m (red).](<../../.gitbook/assets/Figure 19.png>)

Several tests per sample are supported only with separate master and sieve sheets, not with a combined table (see [_Alternative: master and sub-table rows in one table_](complex-measurement-data-import.md#alternative-master-and-sub-table-rows-in-one-table)).

### Alternative: master and sub-table rows in one table

Master records and sub-table rows can also be kept in a single table. For each sample, one row with the master values is followed by its sub-table rows. The master columns and the sub-table columns sit side by side, and each row fills only the part that belongs to it. The _Monitoring point ID_ is filled in every row. In the example workbook, this is the sheet "3 - Combined".

![Sheet "3 - Combined": each master row followed by its sieving rows.](<../../.gitbook/assets/Figure 20.jpeg>)

| Monitoring point ID        | Offset \[cm] | Depth \[m] | … | D-max \[mm] | Particle size \[mm] | % passing \[%] |
| -------------------------- | ------------ | ---------- | - | ----------- | ------------------- | -------------- |
| AE-BH-01 : 2 (0.5 - 0.95m) | 0            | 0.5        | … | 2           |                     |                |
| AE-BH-01 : 2 (0.5 - 0.95m) |              |            |   |             | 0.063               | 15.6           |
| AE-BH-01 : 2 (0.5 - 0.95m) |              |            |   |             | 0.15                | 52.8           |

The import still runs in the same two steps, both from the same table:

{% stepper %}
{% step %}
#### Step 1

On _Parameter links_, select the master data type (_(G1) PSD_). Only the master columns are linked. On the _Import_ step, the sub-table rows are counted under _Data records not imported_ and create no empty master records (in the example: 35 new, 457 not imported).
{% endstep %}

{% step %}
#### Step 2

Start the import again with the same table and select the sub-table (_(G1) PSD > Measurement data PS_). Only the sub-table columns are linked, the _Master record_ column is filled, and this time the master rows are not imported (in the example: 457 new, 35 not imported).
{% endstep %}
{% endstepper %}

![Step 2 from the combined table: Master record column filled, 457 new data records, 35 not imported.](<../../.gitbook/assets/Figure 21.jpeg>)

The result in _Measurement data_ is the same as with two separate tables.

{% hint style="warning" %}
**Limitation:** in GeoDin 15.6.27.18 the combined table supports only one test per sample, in other words one master record per _Monitoring point ID_. If a sample has several tests, distinguished by their offset, use two separate tables instead (see "Several tests on one sample"). Support for several tests per sample in the combined table may follow in a future version.
{% endhint %}

## Related guides

* Video "Importing complex measurement data into GeoDin": the same procedure, narrated, including the combined table (link to be added).
