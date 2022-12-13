# Pug

## Code
- Use 2 spaces for indentation.
- Use double quotes for attribute values.
- Use mixins sparingly, and make sure they are specific to the task they are intended to solve. Avoid creating overly generic mixins that could be used in many different contexts.
  - The exception to this is `Object` and `List`.
- Use line breaks and whitespace to improve the readability of the code.
- Use comments to document the purpose of mixins and other complex code blocks.
- Use the include keyword to include files, rather than the extends keyword. This will help to prevent long inheritance chains.

## Tag Specifics
- `defName` should follow the format `{modName}_{defType}_{name}`, where defType omits the trailing `Def` so for a "Phantom" PawnKindDef, we'd have `Typhon_PawnKind_Phantom`

# C#
## Code
- Use PascalCase for class, struct, and interface names.
- Use camelCase for method and property names.
- Use UPPERCASE_WITH_UNDERSCORES for constant names.
- Use 4-space tabs for indentation.
- Use namespaces to group related classes and avoid naming conflicts. 
  - For example, if you have a class called `TyphonRaid` that inherits from `IncidentWorker`, you could place it in the `Typhon.IncidentWorker` namespace.
- Avoid using Hungarian notation for variable names. Instead, use descriptive names that clearly convey the purpose of the variable. 
- Avoid using single-letter names for variables.
- Avoid using comments. Instead, strive to write simple, self-explanatory code that does not require additional documentation.
- Avoid using the var keyword. Always specify the type of a variable explicitly.