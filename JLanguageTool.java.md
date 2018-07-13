## Variables

**NAME - TYPE - DEFAULT VALUE - DESCRIPTION**
* PUBLIC
  * VERSION - String - 4.3 - JLanguageTool version - right now its on 4.3
  * BUILD_DATE - String - - Format `2013-10-17 16:10` / Can be `null`
  * PATTERN_FILE - String - "grammar.xml" - File with error patterns
  * FALSE_FRIEND_FILE - String - "false-friends.xml" - File with false friend information
  * SENTENCE_START_TAGNAME - String - "SENT_START" - Marks the beginning of a sentence
  * SENTENCE_END_TAGNAME - String - "SENT_END" - Marks the end of a sentence
  * PARAGRAPH_END_TAGNAME - String - "PARA_END" - Marks the end of a paragraph
  * MESSAGE_BUNDLE - String - "org.languagetool.MessagesBundle" - Message bundle for translation

* PRIVATE
  * cache - ResultCache - `none` - [x]
  * userConfig - UserConfig - `none` - [x]
  * maxErrorsPerWordRate - float - `none` - [x]
  * dataBroker - ResourceDataBroker - new DefaultResourceDataBroker - [x]
  * builtinRules - List<Rule> - `none` - Built in rules in languageTool to validate text against. Uses the relevant Languages `Language.getAllBuildInRules()` method to retrieve a list of rules.
  * userRules - List<Rule> - new ArrayList - rules added by user using `addRule()` method.
  * disabledRules - Set<String> - new HashSet - Set of rules disabled using `disableRule()` method.
  * disabledRuleCategories - Set<CategoryId> - new HashSet - Set of categoryIds for disabled rules.
  * enabledRules - Set<String> - new HashSet - List of rules enabled by the user using `enableRule()` method.
  * enabledRuleCategories - Set<CategoryId> - new HashSet - Set of categoryIds for enabled rules.
  * language - Language - `none` - Language being used for analyzing text for errors.
  * motherTongue - Language - `none` - mother tongue being used as part of language to detect certain dialects.
  * printStream - PrintStream - `none` - [x]
  * listUnknownWords - boolean - `none` - Flag deciding whether to list the unknown words in the text provided.
  * unknownWords - Set<String> - `none` - List of unknown words found in the text provided.
  * cleanOverlappingMatches - boolean - `none` - Sets this value to true in Constructor.


## METHODS

**RETURN_TYPE - NAME - PARAMS - DESCRIPTION

* PUBLIC
  * boolean - isPremiumVersion - `none` - Checks whether it's a premium version or not of LanguageTool.
  * ResourceDataBroker - data

