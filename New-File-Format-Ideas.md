## Symbol

* Improved ERC capabilities
  * every pin allows multiple modes, which can be selected in schematic
  * additional constrains: (analog, digital, digital/SDA,... ), voltage range, electrical net (galvanic seperator has two electric independent)
* multiple subsymbols which are graphically independent
* allow embedding of spice symbols
* net ties
* more flexible power Symbol specification
* every element can have arbitrary key-value Paris
* allow specialisation to support atomic parts
* visual alternatives (IEC, ISO, small/big,...)
* pin/gate swapping
  * allow logical specification if pin type is allowed there (including optional register allocation check)
* better link between symbol and footprint (pin name instead of number sometimes?)
* pin can hold multiple numbers (proper alternative for pin-stacking)

## Schematic

* Multiple sheets on a hierarchical sheet
* Allow grouping of parts
* Subschematic templates which can be imported
* Multiple hierarchical entities which are connected via a bus (like in Altium)
* allow specifying default symbol design for hierarchical sheet
* specifying PCB constraints (diff-pair, cap near IC,...)
* interactive simulation graphs like in qucs
* variants support
* improved bus <-> net style