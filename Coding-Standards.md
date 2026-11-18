# Commenting Style

Doxygen comment styling should be used for header files

Example of a good comment:
```c
/**
 * @brief Adds a element to the first empty element                   <- Effect
 * @param list The list the value is to be inserted into              <- Parameters
 * @param data The new list element                                   ...
 * @note Lists may be expanded to accomodate new element              <- Note: referring to possible changes to the structure
 * if there are no empty places                                       <- Comments should not be excessively long
 * @note If you want to know the resulting index use List_Place.      <- Possible suggestion if applicable
 */
Function_Status List_Throw(List *list, void *data);
```

Comments should be otherwise short and simple, brevity is appreciated if it does not sacrifice understanding

# Guidelines for creating files and folders

Files and folders should be named with snake_case.

Folders and files should be created in the terms of organizing asset types (models, audio, textures, etc.) or structure types (Containers, Mathematical types, etc.) with individual types of implementations being within a {data_structure}/types/ directory. 

For example: The model data structure is defined within the model folder as model/model.c with the obj implementation being made in model/types/obj.c

# Code Letter Cases

SCREAMING_SNAKE_CASE for constant values and macros

Ada_Case for Function Names and Structures

snake_case for variables



