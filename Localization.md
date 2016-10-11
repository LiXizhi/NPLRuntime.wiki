## Localization

There are some helper class for you to implement localization. For best practices, please see example in paracraft package, which uses `poedit` to edit and store localization strings with multi-languages.

- Helper class for translation table:
  - [script/ide/Locale.lua](https://github.com/NPLPackages/main/tree/master/script/ide/Locale.lua)
- paracraft examples:
  - [Translation](https://github.com/NPLPackages/paracraft/tree/master/script/apps/Aries/Creator/Game/Common/Translation.lua)
  - [TranslationGetText](https://github.com/NPLPackages/paracraft/tree/master/script/apps/Aries/Creator/Game/Common/TranslationGetText.lua)


### Overview
UTF8 encoding should be used where ever possible in your source code or mcml files. Everything returned from NPL is also UTF8 encoded, except for native file path. 

### Localization Database
To store your language strings, you can use plain table in script or use a third-party tool like Poedit. 
