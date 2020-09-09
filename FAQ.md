### What does an export import do and how is it different from a simple import?

They expose the functions and constants declared in the imported document. see [Imports](https://cad.onshape.com/FsDoc/imports.html).

### How do you update the version used in an import statement in FeatureScript?

If the import statement is to a FeatureScript in the same file then it automatically uses the current version.
If the import statement is to a linked document then there is a version symbol that you can click on to update it.

### How do units work in FeatureScript?
See the [FeatureScript standard library on units](https://cad.onshape.com/documents/12312312345abcabcabcdeff/w/a855e4161c814f2e9ab3698a/e/1d63f39bbbe543ab87196395) for details.
See the [AguaClara unit library](https://cad.onshape.com/documents/ea1c0fef91272adff0cc4b41/w/65efb40b6df7b9206b2a10b5/e/a41761b4a36981818fac696d) for additional definitions.
All calculations are done using standard units (meter, kilogram, second, Kelvin). Thus when you strip the units from a variable by using var.value the result is in the standard units.
Kelvin is the only temperature unit defined because Celsius (unlike all of the other defined units) is NOT a simple multiple of Kelvin.
When a calculated value has units that completely cancel then it is unitless and is no longer a value with units.