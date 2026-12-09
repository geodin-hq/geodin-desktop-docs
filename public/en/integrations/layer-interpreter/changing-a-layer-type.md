---
description: >-
  Reclassify a layer in a borehole's interpretation, for example from sandy
  clay to clay, by choosing a soil or rock type from the picklist.
---

# Changing a layer's soil or rock type

<!-- src: adhoc/2026-12-09_layer-interpreter-dev-input#changing-type -->

You can give a layer in a borehole's interpretation a different soil or rock type, for example to treat a sandy clay as clay in the 3D model. The new type is chosen from a searchable picklist. The field data of the borehole keeps its logged type.

## Requirements

* The Layer Interpreter is open and the borehole is selected. See [Open the Layer Interpreter](overview.md#open-the-layer-interpreter).

## Change the type of a layer

{% stepper %}
{% step %}
#### Step 1: Find the layer

In the borehole's **Interpreted** column, find the layer you want to reclassify.
{% endstep %}
{% step %}
#### Step 2: Open the soil type picklist

**[To confirm: how the Soil type picklist is opened for a layer.]**

The **Soil type** picklist opens, with a search box at the top.
{% endstep %}
{% step %}
#### Step 3: Search for the new type and select it

Type part of the name in the search box, for example `gravel`. The list shows only the matching types, each with its color and code. Click the type you want.
{% endstep %}
{% step %}
#### Step 4: Check the result

The layer in the **Interpreted** column now shows the new type, its code and its color, for example **GRAVEL (501)**. The **Field data** column still shows the logged type.
{% endstep %}
{% step %}
#### Step 5: Save the interpretation

Click **Save interpretation** to keep your changes.
{% endstep %}
{% endstepper %}

***

## Working with soil and rock types

Choosing a type is optional: you only need it where the logged type does not suit the 3D model. You can pick a principal soil type or a principal rock type for a layer.

**[To confirm: whether principal rock types are in the same Soil type picklist or in a separate one.]**

To show one continuous unit in the 3D model, give the matching layer the same type in each borehole. For example, the lowest CHALK (805) layer in a row of boreholes can be changed to GRAVEL (501) in each of them.

**Next step:** [Resetting an interpretation](resetting-an-interpretation.md)
