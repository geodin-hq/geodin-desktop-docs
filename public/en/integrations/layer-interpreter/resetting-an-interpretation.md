---
description: >-
  Undo the changes in a borehole's interpretation and start again from the
  logged field data, which the Layer Interpreter never changes.
---

# Resetting an interpretation

<!-- src: adhoc/2026-12-09_layer-interpreter-dev-input#resetting -->

Resetting throws away the changes you made in a borehole's interpretation, so the **Interpreted** column matches the field data again. This is possible because the Layer Interpreter keeps the field data unchanged at all times. You reset one borehole at a time.

## Requirements

* The Layer Interpreter is open and the borehole is selected. See [Open the Layer Interpreter](overview.md#open-the-layer-interpreter).

## Reset a borehole's interpretation

{% stepper %}
{% step %}
#### Step 1: Find the borehole

Find the borehole whose interpretation you want to undo. Compare its **Interpreted** column with its **Field data** column to see what changed.
{% endstep %}
{% step %}
#### Step 2: Reset the interpretation

**[To confirm: how an interpretation is reset, and whether single layers can be reset as well as the whole borehole.]**

{% hint style="warning" %}
Resetting discards the combined, split and reclassified layers in this borehole's interpretation. The field data is not affected.
{% endhint %}
{% endstep %}
{% step %}
#### Step 3: Check the result

The **Interpreted** column shows the same layers as the **Field data** column.
{% endstep %}
{% step %}
#### Step 4: Save the interpretation

**[To confirm: whether a reset needs Save interpretation to take effect.]**
{% endstep %}
{% endstepper %}

After a reset you can build a new interpretation for the borehole, starting with [Combining layers](combining-layers.md).
