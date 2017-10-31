## CellDesigner -> SBGN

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

## SBGN -> CellDesigner

 - There will be no difference between brief view and usual view for complexes.
 - Every glyph will be associated to a different species with only one alias.
 - Some CellDesigner-specific shapes can only be properly translated from SBGN if a unit of information with adequate text content is provided. Letter case is ignored, meaning "rna", "Rna" and "RNA" will be properly recognized. The needed strings are provided in double quotes:
   * Receptor: "receptor"
   * Ion channels: "ion channel"
   * Truncated protein: "truncated"
   * RNA: "rna"
   * Antisense RNA: "asrna"
   * If no unit of information is provided, it will be assumed that a SBGN macromolecule is a CellDesigner generic protein and a SBGN nucleic acide feature is a CellDesigner gene.