---
description: >-
  Merge adjacent layers in a borehole's interpretation into one layer, to
  simplify thin sublayers before you build a 3D ground model.
---

# Combining layers

<!-- src: adhoc/2026-12-09_layer-interpreter-dev-input#combining -->

Combining merges two or more adjacent layers in a borehole's interpretation into a single layer. Use it to simplify a log with many thin sublayers, so the 3D model in GeoDin Ground shows one representative layer instead. The field data of the borehole stays as it is.

## Requirements

* The Layer Interpreter is open and the borehole is selected. See [Open the Layer Interpreter](overview.md#open-the-layer-interpreter).

## Combine layers in an interpretation

{% stepper %}
{% step %}
#### Step 1: Find the layers to combine

In the borehole's **Interpreted** column, find the adjacent layers you want to merge. The **Field data** column next to it shows the logged layers for comparison.

For example, borehole `BH3/CPT3` starts with **Silty CLAY (202)** over **CLAY (201)** in its field data.
{% endstep %}
{% step %}
#### Step 2: Combine the layers

**[To confirm: how layers are selected and combined in the Interpreted column.]**
{% endstep %}
{% step %}
#### Step 3: Check the result

The layers now show as one layer in the **Interpreted** column. In the example, the top of `BH3/CPT3` becomes a single **CLAY (201)** layer, while the **Field data** column still shows both logged layers.

**[To confirm: which soil or rock type the combined layer takes.]** To give the combined layer a different type, see [Changing a layer's soil or rock type](changing-a-layer-type.md).
{% endstep %}
{% step %}
#### Step 4: Save the interpretation

Click **Save interpretation** to keep your changes.
{% endstep %}
{% endstepper %}

***

## Working with combined layers

You can combine more than two layers at once. In `BH3/CPT3`, four logged layers between roughly 17 and 29 m (LIMESTONE, Silty CLAY, CHALK and LIMESTONE again) can become one **LIMESTONE (804)** layer in the interpretation.

Combining works per borehole. If several boreholes need the same simplification, combine the layers in each of them; showing them side by side helps you keep the interpretations consistent.

**Next step:** [Splitting a layer](splitting-a-layer.md)
