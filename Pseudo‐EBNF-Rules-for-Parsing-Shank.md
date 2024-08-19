# Key

* `this` = exactly 1 this
* `this | that` = this or that
* `this, that` = this then that
* `( that )` = 1 or more that(s)
* `{ that }` = 0 or more that(s)
* `[ that ]` = 0 or 1 that(s)
* `this <- that` = this is made up of (can be rewritten as) that
* `Terminal` (pascal case, should be a TokenType)
* `non_terminal` (snake case)
* A nested rule (e.g. 1.i) adheres to its parent but also includes additional constraints.

# Abstract Rules

1. `construct <- line | form`
2. `form <- header_line, { sub_header_line }, body`
3. `paren_group <- LeftParen, group_main, RightParen`
4. `bracket_group <- LeftBracket, group_main, RightBracket`
5. `unit <- terminal | terminal { | terminal }`
6. `body <- Indent, ( body_line ), Dedent`
7. `line <- line_main, EndOfLine`

# Comments

* A `something_main` non-terminal means the main section of something.
* In a function declaration, you enumerate all the aspects of the function's type. In a function definition, you enumerate all the aspects of the function as a whole, including its type. So if you have a construct for a type itself that enumerates all the aspects of that type as a whole (e.g. a record with the `record` keyword and its name and then the indented block with the names/types of its members), we call it a "type definition" because no more complete construct is needed to enumerate any missing aspects.
  * Similarly, insofar as such a type construct is also a record, we call it a "record definition" because there is no aspect of its "record-ness" that exceeds its "type-ness".

# Rules

0. `file <- top_file_level_construct, { general_file_level_construct }`

1. `top_file_level_construct <- general_file_level_construct | scope_declaration_line`

    1. `general_file_level_construct <- type_definition_construct | variable_declaration_line | scope_directive_line`

        1. `type_definition_construct <- type_definition_form | type_definition_line`

            1. `type_definition_form <- record_definition_form | function_definition_form`

                1. `record_definition_form <- record_definition_header_line, record_definition_body`

                2. `function_definition_form <- function_definition_header_line, { function_definition_sub_header_line }, function_definition_body`

            2. `type_definition_line <- enum_definition_line`

        2. `variable_declaration_line <- ( Variables | Constants ), variable_declaration_line_segment, EndOfLine`

        3. `scope_directive_line <- 

    2. `scope_declaration_line <- Module, Identifier, EndOfLine`

3. `variable_declaration_line_segment <- ( name_segment ), Colon, type_segment`

4. `name_segment <- Identifier, [ Comma ]`

5. `type_segment <- type_segment_with_range | type_segment_without_range`

    1. `array_type_segment <- type_segment_with_range`

# Examples

## type\_definition\_construct

```
record Student
    name : string
    age : integer
```

OR

`enum color = [red, green, blue]`
