# Key

* `this` = exactly 1 this
* `this | that` = this or that
* `this, that` = this then that
* `( that )` = 1 or more that(s)
* `{ that }` = 0 or more that(s)
* `[ that ]` = 0 or 1 that(s)
* `< this | that >, the_other` = (this or that) then the\_other, as opposed to this or (that then the\_other)
* `this = that` = this is made up of (can be rewritten as) that
* `Terminal` (pascal case, should be a TokenType)
* `non_terminal` (snake case)

# Abstract Rules

1. `construct = line | form`
2. `form = header_line, { sub_header_line }, body`
3. `paren_group = LeftParen, group_main, RightParen`
4. `bracket_group = LeftBracket, group_main, RightBracket`
5. `unit = terminal | terminal { | terminal }`
6. `body = Indent, ( body_line ), Dedent`
7. `line = line_main, EndOfLine`

# Comments

* A `something_main` non-terminal means the main section of something.
* In a function declaration, you enumerate all the aspects of the function's type. In a function definition, you enumerate all the aspects of the function as a whole, including its type. So if you have a construct for a type itself that enumerates all the aspects of that type as a whole (e.g. a record with the `record` keyword and its name and then the indented block with the names/types of its members), we call it a "type definition" because no more complete construct is needed to enumerate any missing aspects.
  * Similarly, insofar as such a type construct is also a record, we call it a "record definition" because there is no aspect of its "record-ness" that exceeds its "type-ness".

# Rules

1. `array_type_segment = Array, range_segment, Of, type_segment`
2. `constant_variable_declaration_line = Constants, ???, EndOfLine`
3. `export_line = Export, identifier_segment`
4. `file = top_file_level_construct, { general_file_level_construct }`
5. `function_definition_form = function_definition_header_line, { variable_declaration_line }, function_definition_body`
6. `general_file_level_construct = type_definition_construct | variable_declaration_line | scope_directive_line`
7. `identifier_segment = multi_identifier_segment | Identifier`
8. `identifier_segment_bracket_group = LeftBracket, identifier_segment, RightBracket`
9. `identifier_with_comma = Identifier, Comma`
10. `import_line = Import, < identifier_segment | < Identifier, identifier_segment_bracket_group > >`
11. `multi_identifier_segment = ( identifier_with_comma ), Identifier`
12. `mutable_variable_declaration_line = Variables, mutable_variable_declaration_line_segment, EndOfLine`
13. `mutable_variable_declaration_line_segment = identifier_segment, Colon, type_segment`
14. `range_segment = From Number To Number`
15. `ranged_type_segment = array_type_segment | simple_ranged_type_segment `
16. `record_definition_form = record_definition_header_line, record_definition_body`
17. `simple_rangeable_type_unit = Integer | String | Real | Character`
18. `simple_ranged_type_segment = simple_rangeable_type_unit, range_segment`
19. `scope_declaration_line = Module, Identifier, EndOfLine`
20. `scope_directive_line = import_line | export_line`
21. `top_file_level_construct = general_file_level_construct | scope_declaration_line`
22. `type_definition_construct = type_definition_form | type_definition_line`
23. `type_definition_form = record_definition_form | function_definition_form`
24. `type_definition_line = enum_definition_line`
25. `type_segment = ranged_type_segment | simple_type_unit | unknown_type_segment`
26. `variable_declaration_line = mutable_variable_declaration_line | constant_variable_declaration_line`

# Examples

## type\_definition\_construct

```
record Student
    name : string
    age : integer
```

OR

`enum color = [red, green, blue]`
