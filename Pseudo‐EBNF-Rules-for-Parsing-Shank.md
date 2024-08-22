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

* To understand some of our naming decisions, consider the following example. In C++, a function declaration is a language construct in which you enumerate all the aspects of the function's type. In a function definition, you enumerate all the aspects of the function as a whole, including its type. So if you have a construct for a type itself that enumerates all the aspects of that type as a whole (e.g. a record with the `record` keyword and its name and then the indented block with the names/types of its members), we call it a "type definition" because no more complete construct is needed to enumerate any missing aspects.
  * Similarly, insofar as such a type construct is also a record, we call it a "record definition" because there is no aspect of its "record-ness" that exceeds its "type-ness".

# Rules

001. `array_keyword_token = Array`
002. `array_type_segment = array_keyword_token range_segment of_keyword_token type_segment`
003. `character_literal_token = CharacterLiteral`
004. `colon_token = Colon`
005. `comma_token = Comma`
006. `constant_variable_declaration_line = constants_keyword_token constant_variable_declaration_main end_of_line_token`
007. `constant_variable_declaration_main = { constant_variable_declaration_segment semicolon_token } constant_variable_declaration_segment`
008. `constant_variable_declaration_segment = identifier_token equals_token expression`
009. `constants_keyword_token = Constants`
010. `divide_token = Divide`
011. `end_of_line_token = ~LineBreak EndOfLine`
012. `equals_token = Equals`
013. `export_keyword_token = Export`
014. `export_line = export_keyword_token identifier_segment`
015. `expression = term { < minus_token | plus_token > term }`
016. `factor = number_token | true_token | false_token | string_literal_token | character_literal_token | variable_usage`
017. `false_token = False`
018. `file = top_file_level_construct { general_file_level_construct }`
019. `from_keyword_token = From`
020. `function_definition_form = function_definition_header_line { variable_declaration_line } function_definition_body`
021. `general_file_level_construct = type_definition_construct | variable_declaration_line | scope_directive_line`
022. `identifier_segment = { identifier_token comma_token } identifier_token`
023. `identifier_segment_bracket_group = left_bracket_token identifier_segment right_bracket_token`
024. `identifier_token = Identifier`
025. `import_keyword_token = Import`
026. `import_line = Import < identifier_segment | < identifier_token identifier_segment_bracket_group > >`
027. `left_bracket_token = LeftBracket`
028. `minus_token = Minus`
029. `module_keyword_token = Module`
030. `modulo_token = Mod`
031. `mutable_variable_declaration_line = variables_keyword_token mutable_variable_declaration_line_segment EndOfLine`
032. `mutable_variable_declaration_line_segment = identifier_segment Colon type_segment`
033. `number_token = Number`
034. `of_keyword_token = Of`
035. `plus_token = Plus`
036. `program = ( file )`
037. `range_segment = from_keyword_token number_token to_keyword_token number_token`
038. `ranged_type_segment = array_type_segment | simple_ranged_type_segment `
039. `record_definition_form = record_definition_header_line record_definition_body`
040. `refers_to_token = RefersTo`
041. `right_bracket_token = RightBracket`
042. `scope_declaration_line = module_keyword_token identifier_token end_of_line_token`
043. `scope_directive_line = import_line | export_line`
044. `semicolon_token = Semicolon`
045. `simple_rangeable_type_unit = Integer | String | Real | Character`
046. `simple_ranged_type_segment = simple_rangeable_type_unit range_segment`
047. `string_literal_token = StringLiteral`
048. `term = factor { < times_token | modulo_token | divide_token > factor }`
049. `times_token = Times`
050. `to_keyword_token = To`
051. `top_file_level_construct = general_file_level_construct | scope_declaration_line`
052. `true_token = True`
053. `type_definition_construct = type_definition_form | type_definition_line`
054. `type_definition_form = record_definition_form | function_definition_form`
055. `type_definition_line = enum_definition_line`
056. `type_segment = ranged_type_segment | simple_type_unit | unknown_type_segment`
057. `unknown_type_segment = [ refers_to_token ] identifier_token { identifier_segment }`
058. `variable_declaration_line = mutable_variable_declaration_line | constant_variable_declaration_line`
059. `variables_keyword_token = Variables`


# Examples

## type\_definition\_construct

```
record Student
    name : string
    age : integer
```

OR

`enum color = [red, green, blue]`
