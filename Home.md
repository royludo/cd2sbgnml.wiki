Welcome to the cd2sbgnml wiki!

## Precisions and limitations

These are some points you should keep in mind when translating maps from CellDesigner to SBGN. Not everything can be translated properly. But warnings or errors in the report should tell you when things were omitted or changed.

### Notes and annotations

Notes elements are taken from:
 - `model`
 - `species`
 - `celldesigner:species`
 - `celldesigner:protein`
 - `celldesigner:gene`
 - `celldesigner:RNA`
 - `celldesigner:AntisenseRNA`
 - `reaction`
 - `compartment`

Annotations are taken from:
 - `model`
 - `species`
 - `reaction`
 - `compartment`

### Style

Gradients are not considered.

### Misc

 - Links pointing directly to other links are omitted (see re43 and re42 in CellDesigner sample file components44).