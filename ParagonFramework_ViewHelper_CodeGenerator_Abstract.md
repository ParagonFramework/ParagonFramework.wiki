### Description
ParagonFramework_ViewHelper_CodeGenerator_Abstract is the base class of all code generator classes and defines the getHTML() method. Each code generator class is mapped by the pimcore's fieldtype. If a pimcore object uses a "Number" field, then there has to be a ParagonFramework_ViewHelper_CodeGenerator_Number class that generates the according HTML tag.

### Methods
#### ParagonFramework_ViewHelper_CodeGenerator_Abstract::getHTML($name, $label, $value, $attributes, $styles)

Generates an HTML tag according to the CodeGenerator class. 