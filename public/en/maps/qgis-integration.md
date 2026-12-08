---
description: >-
  Install the GeoDinQGIS plugin in QGIS 3 or QGIS 4 and work with GeoDin
  databases, objects, queries and layouts directly from QGIS.
---

# GeoDinQGIS plugin for QGIS

`GeoDinQGIS` allows you to work with GeoDin databases in QGIS. The plugin connects QGIS to your local GeoDin installation, so you can browse databases, show GeoDin objects on a QGIS map and run GeoDin queries without exchanging files.

## Requirements

* Windows. The plugin communicates with the GeoDin desktop client and does not run on Linux or macOS.
* GeoDin is installed on the same computer, and the database was created using GeoDin.
* QGIS 3.28 or later, or QGIS 4.x. The plugin supports both versions from the same release. Version details are listed on the [plugin page in the QGIS plugin repository](https://plugins.qgis.org/plugins/GeODinQGIS/).

## Install the GeoDinQGIS plugin

{% stepper %}
{% step %}
#### Step 1: Open the QGIS Plugin Manager

You can install the plugin with the integrated QGIS Plugin Manager. Open the **Plugins** menu and choose **Manage and Install Plugins**.
{% endstep %}
{% step %}
#### Step 2: Search for the plugin

Enter **GeoDinQGIS** in the search box, select the plugin and click **Install Plugin**. The most current version of the plugin is installed.
{% endstep %}
{% step %}
#### Step 3: Launch the plugin

After the installation, the plugin can be launched from the QGIS toolbar.
{% endstep %}
{% endstepper %}

Information on different versions of `GeoDinQGIS` can be found here: https://plugins.qgis.org/plugins/GeODinQGIS/.

{% hint style="warning" %}
QGIS 3 and QGIS 4 are separate installations with separate plugin folders and user settings. If you use both, install the plugin in each QGIS version.
{% endhint %}

<details>

<summary>The plugin reports a missing Python module</summary>

QGIS ships its own Python environment. If the plugin reports that a module such as `win32com` (package `pywin32`), `pyodbc` or `psycopg2` is missing, install the package into the QGIS Python environment:

1. Close QGIS.
2. Open the **OSGeo4W Shell** that was installed with QGIS.
3. Run the install command for the missing package, for example:

```bash
python -m pip install pywin32 pyodbc psycopg2-binary
```

4. Start QGIS again.

</details>

## Optional settings

* **Load this configuration automatically when QGIS starts** (DataDictionary dialog) -> QGIS loads the selected DDX configuration on startup, for new projects, and for QGIS projects that have no GeoDinQGIS settings of their own. Projects with their own GeoDinQGIS settings keep using them. The option is stored in your QGIS user settings, not in the QGIS project, so set it separately in QGIS 3 and QGIS 4.

***

## Working with GeoDinQGIS

`GeoDinQGIS` offers the following functionality:

* Display of databases, projects and objects
* Display of GeoDin objects in a QGIS map
* Add new objects in GeoDin
* Execute GeoDin queries
* Create user queries in QGIS
* Display of GeoDin layouts

A database entry with an invalid connection in the GeoDin configuration is marked as invalid in the plugin. All other databases still load, so you can keep working while the faulty connection is fixed in GeoDin.

{% hint style="info" %}
Detailed information and instructions on all these features and on installation can be found in the integrated GeoDinQGIS help.
{% endhint %}
