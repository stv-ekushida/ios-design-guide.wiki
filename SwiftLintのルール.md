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
|closure_parameter_position |クロージャの引数リストはクロージャの始まり{と同じ行にあるべき．| |
|closure_spacing  |クロージャ内の式はカッコの間に1つのスペースがあるべき| |
|colon |:は変数名の直後に書き，型名はその後に1スペース開けて書くべき| |
|comma |,の前にはスペースを入れず，,の後には1つのスペースを入れるべき| |
|compiler_protocol_init |リテラルを直接書き並べて初期化するタイプのinitializerは直接呼び出すべきではない| |
|conditional_returns_on_newline |条件文は始まった行の次の行でreturnするべき|◯|
|contains_over_first_not_nil  | | |
|control_statement |if等の制御文の条件式部分は( )で囲むべきでない|◯|
|custom_rules | | |
|cyclomatic_complexity　|関数内の複雑性(ネストの深いifやifの連続)はさけるべき| |
|discarded_notification_center_observer   | | |
|discouraged_direct_init  |NotificationCenter.addObserver(forName:object:queue:using:)で追加されたobserverは後で除去できるように変数に格納して保持するべき| |
|dynamic_inline  |@inline指定とdynamicを同時に使うべきでない| |
|empty_count |要素が何もないことを確認する際はcount == 0よりもisEmptyを用いるべき|◯|
|empty_enum_arguments |末尾クロージャを使用するときはメソッド名の後に引数のない空の()は書くべきでない|◯|
|empty_parameters |関数の引数がない時，Void ->でなく() ->を用いるべき| |
|empty_parentheses_with_trailing_closure |末尾クロージャを使用するときはメソッド名の後に引数のない空の()は書くべきでない|◯|
|explicit_enum_raw_value | | |
|explicit_init  |明示的な.init()メソッドの呼び出しは避けるべき| |
|explicit_top_level_acl | | |
|explicit_type_interface   | | |
|extension_access_modifier | | |
|fallthrough | | |
|fatal_error_message     | | |
|file_header |各ファイルは一貫性のあるヘッダコメントを持つべき|◯|
|file_length  |ファイルの行数は多くなりすぎないようにすべき|◯|
|first_where |.filter { }.firstよりも.first(where:)を用いべき| |
|for_where  |for文において，その内部でifによる値チェック処理しかしないのであればwhere句を使用すべき|◯|
|force_cast |強制キャスト(as!)は避けるべき|◯|
|force_try |try!の使用は避けるべき|◯|
|force_unwrapping |強制アンラップは避けるべき|◯|
|function_body_length  |関数の行数は長くすべきでない(41行以上)|◯|
|function_parameter_count |関数の引数は少なくすべき(6個以内）| |
|generic_type_name　|ジェネリクスの型名は大文字のアルファベットから初めて，英数字のみを含み，かつ1〜20文字の長さにするべき| |
|identifier_name  |変数名等の識別子は小文字で始まるか全て大文字の英数字だけで構成させるべき| |
|implicit_getter   |read-onlyな計算プロパティはgetキーワードを書くべきでない|◯|
|implicit_return  | | |
|implicitly_unwrapped_optional  | | |
|is_disjoint   | | |
|joined_default_parameter  | | |
|large_tuple   |タプルのメンバは少なめにすべき| |
|leading_whitespace |ファイルの先頭に空白類文字を含むべきでない|◯|
|legacy_cggeometry_functions | | |
|legacy_constant | | |
|legacy_constructor | | |
|legacy_nsgeometry_functions  | | |
|let_var_whitespace  | | |
|line_length  |1行における文字数は多くなりすぎないようにすべき| |
|literal_expression_end_indentation | | |
|mark　|MARKコメントは正しいフォーマットで書くべき|◯|
|multiline_arguments    | | |
|multiline_parameters   | | |
|multiple_closures_with_trailing_closure | | |
|nesting　| ネスト型は深くても1レベルの深さまで，その他の文は深くても5レベルの深さまでのネストに留めるべき| |
|nimble_operator | | |
|no_extension_access_modifier  | | |
|no_grouping_extension | | |
|notification_center_detachment |NSNotificationCenterに登録したobserverはクラスのdeinit内で除去するべき|◯|
|number_separator     |大きな数値を書く際はセパレータ(1_000_000 みたいな)を書くべき| |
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

