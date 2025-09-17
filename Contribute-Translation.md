# Codes for the Representation of Names of Languages
* https://www.loc.gov/standards/iso639-2/php/code_list.php

# Localization File Name to Language Mapping

This document provides a comprehensive overview of the file-to-language mapping of the existing localization files as defined in the `windirstat\langs.rc` resource file. These localization files are used by WinDirStat to locate and load the correct embedded localization file data for each language, please ensure all strings and UI elements are correctly translated, WinDirStat would fallback using the string entries  in English (Neutral) if there is missing entries in the localization file.

The localization files are located in the `windirstat\res\langs\` directory of the repository.

**Note:** The WinDirStat project uses these `.txt` files during development, but the `.bin` files of the same name are generated from them as part of the build process for use to compile the binary executables.

| File Name | Language Name | Code Page |
| :--- | :--- | :--- |
| `lang_cs.txt` | Czech (Czech Republic) | 1250 |
| `lang_de.txt` | German (Germany) | 1252 |
| `lang_en.txt` | English (Neutral) | 1252 |
| `lang_es.txt` | Spanish (Neutral) | 1252 |
| `lang_et.txt` | Estonian (Neutral) | 1257|
| `lang_fi.txt` | Finnish (Finland) | 1252 |
| `lang_fr.txt` | French (France) | 1252 |
| `lang_hk.txt` | Chinese (Traditional, Hong Kong) | 950 |
| `lang_hu.txt` | Hungarian (Hungary) | 1250 |
| `lang_it.txt` | Italian (Italy) | 1252 |
| `lang_ja.txt` | Japanese (Neutral) | 932 |
| `lang_ko.txt` | Korean (Neutral) | 949 |
| `lang_nl.txt` | Dutch (Netherlands) | 1252 |
| `lang_no.txt` | Norwegian (Norway) | 1252 |
| `lang_pl.txt` | Polish (Poland) | 1250 |
| `lang_pt.txt` | Portuguese (Brazil) | 1252 |
| `lang_ru.txt` | Russian (Russia) | 1251 |
| `lang_sv.txt` | Swedish (Sweden) | 1252 |
| `lang_tr.txt` | Turkish (Neutral) | 1254 |
| `lang_zh.txt` | Chinese (Simplified) | 936 |