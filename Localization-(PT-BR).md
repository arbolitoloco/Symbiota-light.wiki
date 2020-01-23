Symbiota-Light is currently available in English and Spanish, and it's being localized into Brazilian Portuguese. 
For anyone interested in translating the framework into additional languages, here are the summarized instructions on how do achieve it:

## How to translate Symbiota to a new language

1. Add support to the language, by adding a two-letter code in the `$langArr` array inside class `LanguageAdmin`.
2. Add the selector to the added language at the `header_template_multi_lang.php` header file.
3. Create the duplicate files available inside folder `content/lang`, naming them following the pattern `filename.languagecode_template.php` or `filename.languagecode.php`, and translate the variables inside them.

That's it! If you activate the multi-language header (by renaming the file from `header_template_multi_lang.php` to `header_multi_lang.php`, you should be able to select the language you added.