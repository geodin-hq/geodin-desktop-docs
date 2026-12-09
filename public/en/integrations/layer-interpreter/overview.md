---
description: >-
  Simplify a borehole's logged layers into an interpretation for 3D ground
  models in GeoDin Ground, while the original field data stays unchanged.
---

# Layer Interpreter plugin

<!-- src: adhoc/2026-12-09_layer-interpreter-dev-input#overview -->

The Layer Interpreter plugin lets you build an interpretation of a borehole's layers next to the field data you logged. In the interpretation you can combine layers, split a layer, or change a layer's soil or rock type, for example from sandy clay to clay. The field data itself never changes.

Interpretations are made for 3D ground modeling. A field log often holds many thin sublayers, which makes a 3D model busy and hard to read. When you bring the borehole into Civil 3D with GeoDin Ground, the model can use your interpretation instead, so it shows a simpler and more representative stratigraphy.

What you can do with the plugin:

* [Combining layers](combining-layers.md) - merge adjacent layers into one.
* [Splitting a layer](splitting-a-layer.md) - divide one layer into several.
* [Changing a layer's soil or rock type](changing-a-layer-type.md) - reclassify a layer from the soil type picklist.
* [Resetting an interpretation](resetting-an-interpretation.md) - go back to the field data.

## Requirements

* The Layer Interpreter plugin is installed. See [Installing plug-ins](../../plug-ins-and-tools/installing-plug-ins.md).
* A project with boreholes of one of these object types:
  * [AGS 4](../../navigating-the-geodin-workspace/object-types/ags-4.md)
  * [Geotechnical Investigation EN ISO 22475](../../navigating-the-geodin-workspace/object-types/geotechnical-investigation-en-iso-22475.md)
  * SEP3 borehole database (German state-authority format; see the German Help Center article [Aufschluss Bohrdatenbank SEP 3](https://support.geodin.com/hc/de/articles/360016072840-Aufschluss-Bohrdatenbank-SEP-3))
  * (G1) Location

## Open the Layer Interpreter

{% stepper %}
{% step %}
#### Step 1: Start the plugin

**[To confirm: where the Layer Interpreter is started in GeoDin.]**

The **Layer interpreter** window opens. The **Select boreholes** list on the left shows the boreholes in the project. Until you select one, the window shows the message "Nothing selected".
{% endstep %}
{% step %}
#### Step 2: Select the boreholes to work on

Click a borehole in the **Select boreholes** list. To show more than one, Ctrl+Click each borehole you want, or click **Select all**. **Deselect all** clears the selection.

Each selected borehole appears with two columns side by side: **Field data** on the left and **Interpreted** on the right. You make all changes in the **Interpreted** column.
{% endstep %}
{% endstepper %}

## Optional display settings

* **Ruler visible** -> shows or hides the rulers.
* **Interpretation visible** -> shows or hides the **Interpreted** columns.
* **Zoom** slider at the bottom and the zoom buttons on the right -> change the vertical scale.

***

## Working with interpretations

### Field data and interpretations

GeoDin stores an interpretation next to the field data of the borehole. The plugin never edits, overwrites or deletes the field data, so you can try out an interpretation without putting your logged layers at risk. Resetting an interpretation brings the **Interpreted** column back to the field data.

Each borehole has its own interpretation. You can show several boreholes side by side to compare them, but every change you make belongs to the borehole whose **Interpreted** column you edit. Click **Save interpretation** to keep your changes.

Layers are labeled with their soil or rock type and its code, for example `CLAY (201)` or `LIMESTONE (804)`. A ruler with collar elevations runs along the left side, and each borehole has its own depth ruler.

### Using interpretations in Civil 3D

When you import a borehole into Civil 3D with GeoDin Ground, you choose whether the model uses the field data or the interpretation. If the borehole has an interpretation, GeoDin Ground suggests it by default. See the [GeoDin Ground documentation](https://docs.geodin.com/geodin-ground) for the import itself.
