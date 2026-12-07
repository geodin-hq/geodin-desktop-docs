# Importing complex data types in GeoDin – quick reference

## Purpose

A complex data type is characterized by data stored on two or more levels: one **master record** per test (e.g. the overall results of a Particle size distribution test, data type _(G1) PSD_) and a **sub-table** of related measurements attached to each master record (e.g. particle size and % passing). Data import accordingly occurs in two steps: one for the master records, and one for the sub-table rows.

This is a quick reference to the full guide [_Importing complex data types in GeoDin_](https://claude.ai/artifact/EqQck6K59KzRqxzwW4T9k8), which explains each step with a worked example and screenshots.

## The import process at a glance

The diagram below shows the import for the data type _(G1) PSD_ (Particle size distribution) of the object type G1 - Location. Data is imported by means of two tables - _Master table_ and _sievings_ - for the master records and the sub-tables respectively. Step 1 imports the master table, one master record per row. Step 2 imports the sub-table rows: each row is attached to the master record with the same _Monitoring point ID_.

\[embedded content: complex data type import · two tables, two steps]

{% hint style="warning" %}
**Important: the measurement points must already exist in the GeoDin database**, e.g. samples from a previous import or, depending on the data type, other objects such as locations. The import only attaches data to existing measurement points; it does not create them. For importing samples, see the section [_Batch import workflow (General > Samples > Measurements)_](https://docs.geodin.com/importing-data/import#batch-import-workflow-general-greater-than-samples-greater-than-measurements) in the GeoDin documentation.
{% endhint %}

## The import file

The data can be arranged in two ways. In both, every row carries a key column with the identifier of the measurement point which is used by GeoDin to identify separate data rows (for samples, _Monitoring point ID_).

{% tabs %}
{% tab title="Two separate tables" %}
Two worksheets in an Excel workbook, or two CSV/text files:

* **Master table:** one row per master record, with the key column (Monitoring point ID) and the parameters of the master data records. If a measurement point has several master records (several tests, distinguished by their offset), both tables (Master and Sub-tables) also need an _Offset_ column; see the section [_Several tests on one sample_](https://claude.ai/artifact/EqQck6K59KzRqxzwW4T9k8) in the full guide.
* **Sub-tables:** one row per sub-table row, with the key column (Monitoring point ID) and the sub-table parameters. Each value of the measurement point appears typically several times, one for each row of a sub-table.
{% endtab %}

{% tab title="One combined table" %}
Master and sub-table columns side by side. For each measurement point, one row with the master values is followed by its sub-table rows; each row fills only its own part, and the key column is filled in every row.

The import still runs in two steps, both from the same table. For an example and more details, see the section [_Alternative: master and sub-table rows in one table_](https://claude.ai/artifact/EqQck6K59KzRqxzwW4T9k8) in the full guide.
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

## See also

* [Importing complex data types in GeoDin](https://claude.ai/artifact/EqQck6K59KzRqxzwW4T9k8): the full guide, with a worked example, screenshots of every step, several tests per sample and the combined table.
