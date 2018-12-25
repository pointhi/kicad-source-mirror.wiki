## Symbol

* Improved ERC capabilities
  * every pin allows multiple modes, which can be selected in schematic
  * additional constraints: (analog, digital, digital/SDA,... ), voltage range, electrical net (galvanic separator has two electric independent netgroups)
* multiple subsymbols which are graphically independent
* allow embedding of spice symbols
* embedding of datasheet?
* net ties
* more flexible power Symbol specification
* every element can have arbitrary key-value Pairs
* allow specialization to support atomic parts
* visual alternatives (IEC, ISO, small/big,...)

  ![](https://i.imgur.com/fizlQOE.png)
* pin/gate swapping
  * allow logical specification if pin type is allowed there (including optional register allocation check)
* better link between symbol and footprint (pin name instead of number sometimes?)
* pin can hold multiple numbers (proper alternative for pin-stacking)

## Schematic

* Multichannel hierarchical sheets ([AD: Multi-Sheet and Multi-Channel Design](https://www.altium.com/documentation/18.0/display/ADES/((Multi-Sheet+and+Multi-Channel+Design))_AD))
  ![](https://www.altium.com/documentation/sites/default/files/resize/wiki_attachments/296859/RepeatSyntax-highlight_AD18_0-900x460.png)
* Allow grouping of parts/nets ([AD: Defining Net Classes by Area on a Schematic](http://wiki.altium.com/pages/viewpage.action?pageId=37586641))
  ![](http://wiki.altium.com/download/attachments/11763795/BlanketDirective_Highlighting.png?version=1&modificationDate=1246875899716)
* Subschematic templates which can be imported ([LP:  Support Design Blocks and prebuild Subschematics](https://bugs.launchpad.net/kicad/+bug/1797683), [AD: Design Reuse](https://www.altium.com/documentation/18.0/display/ADES/((Design+Reuse))_AD))
* Multiple hierarchical entities which are connected via a bus (like in Altium)
* allow specifying default symbol design for hierarchical sheet
* specifying PCB constraints (diff-pair, cap near IC,...)
* interactive simulation graphs like in qucs
* variants support
* improved bus <-> net style
  ![](https://i.snag.gy/xrQFWc.jpg)