# .swiftlint.yml

```
# 対象にするパス
included:
  - <プロジェクト名>
  - <プロジェクト名>Tests

# 対象から除外するパス
excluded:
  - Pods
  - Tests/SwiftLintFrameworkTests/Resources

# 採用するopt-inルール
opt_in_rules:
  - empty_count
  - file_header
  - explicit_init
  - closure_spacing
  - overridden_super_call
  - redundant_nil_coalescing
  - nimble_operator
  - attributes
  - operator_usage_whitespace
  - closure_end_indentation
  - first_where
  - sorted_imports
  - object_literal
  - number_separator
  - prohibited_super_call
  - fatal_error_message

file_header:
  required_pattern: |
                    \/\/
                    \/\/  .*?\.swift
                    \/\/  SwiftLint
                    \/\/
                    \/\/  Created by .*? on \d{1,2}\/\d{1,2}\/\d{2}\.
                    \/\/  Copyright © \d{4} Realm\. All rights reserved\.
                    \/\/
file_length: 600
line_length: 120
number_separator:
  minimum_length: 5
variable_name_min_length:
  - 3
  - 2
force_cast: error
force_try: error

# 無効にするルール
disabled_rules:
  - leading_whitespace
  - trailing_whitespace
  - file_header
```

### ルールの一覧

```
swiftlint rules
```

| ルール | 説明 | 必須 |
|---|---|---|
|array_init | | |
|attributes | | |
|block_based_kvo | | |
|class_delegate_protocol|Protcolはweakで保持される可能性があるため、class-onlyなProtocolにすべき |◯|
|closing_brace |}の後に)が続く場合，間に空白があるべきでない| |
|closure_end_indentation  | | |
|closure_parameter_position | | |
|closure_spacing  | | |
|colon | | |
|comma | | |
|compiler_protocol_init      | | |
|conditional_returns_on_newline  | | |
|contains_over_first_not_nil  | | |
|control_statement | | |
|custom_rules | | |
|cyclomatic_complexity    | | |
|discarded_notification_center_observer   | | |
|discouraged_direct_init  | | |
|dynamic_inline  | | |
|empty_count | | |
|empty_enum_arguments | | |
|empty_parameters  | | |
|empty_parentheses_with_trailing_closure | | |
|explicit_enum_raw_value | | |
|explicit_init  | | |
|explicit_top_level_acl | | |
|explicit_type_interface   | | |
|extension_access_modifier | | |
|fallthrough | | |
|fatal_error_message     | | |
|file_header | | |
|file_length  | | |
|first_where | | |
|for_where  | | |
|force_cast | | |
|force_try | | |
|force_unwrapping | | |
|function_body_length  | | |
|function_parameter_count | | |
|generic_type_name     | | |
|identifier_name  | | |
|implicit_getter   | | |
|implicit_return  | | |
|implicitly_unwrapped_optional  | | |
|is_disjoint   | | |
|joined_default_parameter  | | |
|large_tuple   | | |
|leading_whitespace     | | |
|legacy_cggeometry_functions | | |
|legacy_constant | | |
|legacy_constructor | | |
|legacy_nsgeometry_functions  | | |
|let_var_whitespace  | | |
|line_length  | | |
|literal_expression_end_indentation | | |
|mark   | | |
|multiline_arguments    | | |
|multiline_parameters   | | |
|multiple_closures_with_trailing_closure | | |
|nesting     | | |
|nimble_operator | | |
|no_extension_access_modifier  | | |
|no_grouping_extension | | |
|notification_center_detachment | | |
|number_separator     | | |
|object_literal  | | |
|opening_brace | | |
|operator_usage_whitespace | | |
|operator_whitespace     | | |
|overridden_super_call  | | |
|override_in_extension | | |
|pattern_matching_keywords | | |
|private_outlet | | |
|private_over_fileprivate   | | |
|private_unit_test | | |
|prohibited_super_call    | | |
|protocol_property_accessors_order | | |
|quick_discouraged_call | | |
|quick_discouraged_focused_test | | | 
|quick_discouraged_pending_test | | |
|redundant_discardable_let  | | |
|redundant_nil_coalescing | | |
|redundant_optional_initialization | | |
|redundant_string_enum_value | | |
|redundant_void_return     | | |
|return_arrow_whitespace | | |
|shorthand_operator       | | |
|single_test_class | | |
|sorted_first_last | | |
|sorted_imports  | | |
|statement_position | | |
|strict_fileprivate | | |
|superfluous_disable_command  | | |
|switch_case_alignment | | |
|switch_case_on_newline | | |
|syntactic_sugar  | | |
|todo    | | |
|trailing_closure | | |
|trailing_comma | | |
|trailing_newline | | |
|trailing_semicolon | | |
|trailing_whitespace | | |
|type_body_length | | |
|type_name | | |
|unneeded_break_in_switch | | |
|unneeded_parentheses_in_closure_argument | | |
|unused_closure_parameter  | | |
|unused_enumerated  | | |
|unused_optional_binding | | |
|valid_ibinspectable  | | |
|vertical_parameter_alignment  | | |
|vertical_parameter_alignment_on_call      | | |
|vertical_whitespace | | |
|void_return  | | |
|weak_delegate | | |
|xctfail_message | | |

