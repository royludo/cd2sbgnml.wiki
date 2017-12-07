Translation direction: CellDesigner -> SBGN-ML

This example file is one of the samples distributed with CellDesigner. It is called `components44.xml` and is also provided in this repository's samples folder.

## Full results

<table>
<tr>
<td>The original file exported from CellDesigner</td>
<td>The translated SBGN exported from Newt</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/components44_original.png" width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/sbgn_newt.png" width="500px"></td>
</tr>
<tr>
<td>The translated SBGN exported from the SBGN rendering webservice</td>
<td>The translated SBGN exported from Vanted</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/sbgn_webrender.png" width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/sbgn_vanted.png" width="500px"></td>
</tr>
</table>


## Highlights

### Proteins

 - CellDesigner has representations for 2 things that can't be properly translated to SBGN:
   * active/inactive state: active entities have a dashed line on the outside of their shape.
   * hypothetical entities: have a dashed border.
 - Those 2 variables are lost during the translation.
 - Anything that isn't a unit of information or a state variable is also not translated (like the binding region box).
 - The number of multimer unit can be over 2 in CellDesigner and is graphically shown. It is kept in SBGN in the form of a unit of information containing `N:unit count`, as SBGN doesn't graphically represent more than 2 units.

<table>
<tr>
<td>CellDesigner</td>
<td>Newt</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl1_cd.png" width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl1_newt.png" width="500px"></td>
</tr>
<tr>
<td>SBGN rendering webservice</td>
<td>Vanted</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl1_webrender.png"  width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl1_vanted.png"  width="500px"></td>
</tr>
</table>

### Other glyphs and state variables

<table>
<tr>
<td>CellDesigner</td>
<td>Newt</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl2_cd.png" width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl2_newt.png" width="500px"></td>
</tr>
<tr>
<td>SBGN rendering webservice</td>
<td>Vanted</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl2_webrender.png"  width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl2_vanted.png"  width="500px"></td>
</tr>
</table>

### Reactions

<table>
<tr>
<td>CellDesigner</td>
<td>Newt</td>
<td>SBGN rendering webservice</td>
<td>Vanted</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl3_cd.png" width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl3_newt.png" width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl3_webrender.png"  width="500px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl3_vanted.png"  width="500px"></td>
</tr>
</table>

### Unknown logic gate

Unknown logic gates have no counterpart in SBGN and cannot be translated properly. To avoid losing too much information, the decision was made to directly link the concerned input entities to the output process.

<table>
<tr>
<td>CellDesigner</td>
<td>Newt</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl4_cd.png" width="200px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl4_newt.png" width="200px"></td>
</tr>
</table>

### Direct links to other links

Links pointing to other links are only valid for SBGN ER, which is not supported by the translator. Such links will be discarded by the translator.

<table>
<tr>
<td>CellDesigner</td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl5_cd.png" width="400px"></td>
</tr>
<tr>
<td>Newt</td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl5_newt.png" width="400px"></td>
</tr>
</table>

### Ports

 - Automatic port generation (here for the AND logic gate) can lead to some change for the links orientation, and some ugly discrepancies depending on how the SBGN is rendered. This is especially true for compact networks. This is due to the ports length being fixed. A more beautiful network can be obtained if enough space is left between every node.
 - Note that unspecified entities (the `And` in the example below) are sometimes used as a label in some network. They are valid CellDesigner and SBGN entities, and are translated as is, even when wrongly placed. Be careful how you use them.

<table>
<tr>
<td>CellDesigner</td>
<td>Newt</td>
</tr>
<tr>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl6_cd.png" width="200px"></td>
<td><img src="https://github.com/royludo/cd2sbgnml/wiki/images/example_components44/hl6_newt.png" width="200px"></td>
</tr>
</table>
