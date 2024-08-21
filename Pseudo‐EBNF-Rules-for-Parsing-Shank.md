# Key

* `this` = exactly 1 this
* `this | that` = this or that
* `this that` = this then that
* `( that )` = 1 or more that(s)
* `{ that }` = 0 or more that(s)
* `[ that ]` = 0 or 1 that(s)
* `< this | that > the_other` = (this or that) then the\_other, as opposed to this or (that then the\_other)
* `this = that` = this is made up of (can be rewritten as) that
* `Terminal` (pascal case, should be a TokenType)
* `non_terminal` (snake case)
* `~SomeTerminal` = any terminal except SomeTerminal

# Abstract Rules

1. `construct = line | form`
2. `form = header_line { sub_header_line } body`
3. `paren_group = LeftParen group_main RightParen`
4. `bracket_group = LeftBracket group_main RightBracket`
5. `unit = terminal | terminal { | terminal }`
6. `body = Indent ( body_line ) Dedent`
7. `line = line_main EndOfLine`

# Comments

* In a function declaration, you enumerate all the aspects of the function's type. In a function definition, you enumerate all the aspects of the function as a whole, including its type. So if you have a construct for a type itself that enumerates all the aspects of that type as a whole (e.g. a record with the `record` keyword and its name and then the indented block with the names/types of its members), we call it a "type definition" because no more complete construct is needed to enumerate any missing aspects.
  * Similarly, insofar as such a type construct is also a record, we call it a "record definition" because there is no aspect of its "record-ness" that exceeds its "type-ness".

# Rules

001. `array_keyword_token = Array`
002. `array_type_segment = array_keyword_token range_segment of_keyword_token type_segment`
003. `colon_token = Colon`
004. `comma_token = Comma`
005. `constant_variable_declaration_line = constants_keyword_token ??? end_of_line_token`
006. `constants_keyword_token = Constants`
007. `end_of_line_token = ~LineBreak EndOfLine`
008. `export_keyword_token = Export`
009. `export_line = export_keyword_token identifier_segment`
010. `file = top_file_level_construct { general_file_level_construct }`
011. `from_keyword_token = From`
012. `function_definition_form = function_definition_header_line { variable_declaration_line } function_definition_body`
013. `general_file_level_construct = type_definition_construct | variable_declaration_line | scope_directive_line`
014. `identifier_segment = multi_identifier_segment | identifier_token`
015. `identifier_segment_bracket_group = left_bracket_token identifier_segment right_bracket_token`
016. `identifier_token = Identifier`
017. `identifier_with_comma = Identifier Comma`
018. `import_keyword_token = Import`
019. `import_line = Import < identifier_segment | < identifier_token identifier_segment_bracket_group > >`
020. `left_bracket_token = LeftBracket`
021. `module_keyword_token = Module`
022. `multi_identifier_segment = ( identifier_with_comma ) identifier_token`
023. `mutable_variable_declaration_line = variables_keyword_token mutable_variable_declaration_line_segment EndOfLine`
024. `mutable_variable_declaration_line_segment = identifier_segment Colon type_segment`
025. `number_token = Number`
026. `of_keyword_token = Of`
027. `program = ( file )`
028. `range_segment = from_keyword_token number_token to_keyword_token number_token`
029. `ranged_type_segment = array_type_segment | simple_ranged_type_segment `
030. `record_definition_form = record_definition_header_line record_definition_body`
031. `refers_to_token = RefersTo`
032. `right_bracket_token = RightBracket`
033. `scope_declaration_line = module_keyword_token identifier_token end_of_line_token`
034. `scope_directive_line = import_line | export_line`
035. `simple_rangeable_type_unit = Integer | String | Real | Character`
036. `simple_ranged_type_segment = simple_rangeable_type_unit range_segment`
037. `to_keyword_token = To`
038. `top_file_level_construct = general_file_level_construct | scope_declaration_line`
039. `type_definition_construct = type_definition_form | type_definition_line`
040. `type_definition_form = record_definition_form | function_definition_form`
041. `type_definition_line = enum_definition_line`
042. `type_segment = ranged_type_segment | simple_type_unit | unknown_type_segment`
043. `unknown_type_segment = [ refers_to_token ] identifier_token { identifier_segment }`
044. `variable_declaration_line = mutable_variable_declaration_line | constant_variable_declaration_line`
045. `variables_keyword_token = Variables`


# Examples

## type\_definition\_construct

```
record Student
    name : string
    age : integer
```

OR

`enum color = [red, green, blue]`
