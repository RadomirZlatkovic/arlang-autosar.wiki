# Language
DSL is built using Langium. It is well document on [Langium website](https://langium.org/), and it is also open-source on [github](https://github.com/eclipse-langium/langium).

The code base is created using [***yo generator*** for langium](https://yeoman.io/generators/) version [3.2.0](https://www.npmjs.com/package/langium/v/3.2.0).

# Translation ARXML -> Arlang
Additional metadata files (*.json* files inside *.arlang* folder) are created alongside Arlang files. They are needed to modify ARXML files. Without it, only new elements can be appended.

# Translation Arlang -> ARXML
After Arlang files are translated to ARXML files, ARXML -> Arlang translation is also run to keep Arlang files in sync with new ARXML files (metadata files are also regenerated). This means that any comments or different formatting will be lost upon translation.

# Validator
This is intended for a vendor to provide it's implementation, as this can be specific. Language should always be the same, validation should change depending on who provides the product.