# Codes for the Representation of Names of Languages
* https://www.loc.gov/standards/iso639-2/php/code_list.php

# Testing your translations

WinDirStat have built-in function to load external localization file for testing without recompile the binary
1. Name your translated language file to lang_en.txt and place it the same location as WinDirStat exe file
2. Go to `Options` → `Settings` → `General`, set the Language to `English` and restart


# Localization File Name to Language Mapping

This document provides a comprehensive overview of the file-to-language mapping of the existing localization files as defined in the `windirstat\langs.rc` resource file. These localization files are used by WinDirStat to locate and load the correct embedded localization file data for each language, please ensure all strings and UI elements are correctly translated, WinDirStat would fallback using the string entries  in English (Neutral) if there is missing entries in the localization file.

The localization files are located in the `windirstat\res\langs\` directory of the repository.

**Note:** The WinDirStat project uses these `.txt` files during development, but the `.bin` files of the same name are generated from them as part of the build process for use to compile the binary executables.

| Language Name | File Name | Code Page | Translator | Contributer |
|:---|:---|:---|:---|:---|
| Chinese (Simplified) | `lang_zh.txt` | 936 | |
| Chinese (Traditional, Hong Kong) | `lang_hk.txt` | 950 | @harryytm ||
| Czech (Czech Republic) | `lang_cs.txt` | 1250 ||@PEERSOFTdev |
| Dutch (Netherlands) | `lang_nl.txt` | 1252 || @BudsieBuds |
| English (Neutral) | `lang_en.txt` | 1252 ||
| Estonian (Neutral) | `lang_et.txt` | 1257 ||
| Finnish (Finland) | `lang_fi.txt` | 1252 |||
| French (France) | `lang_fr.txt` | 1252 || @ebourg |
| German (Germany) | `lang_de.txt` | 1252 || @rk-pse |
| Hungarian (Hungary) | `lang_hu.txt` | 1250 |||
| Italian (Italy) | `lang_it.txt` | 1252 || @vittoso |
| Japanese (Neutral) | `lang_ja.txt` | 932 | @ShortArrow |
| Korean (Neutral) | `lang_ko.txt` | 949 | @VenusGirl ||
| Norwegian (Norway) | `lang_no.txt` | 1252 || @TilKenneth |
| Polish (Poland) | `lang_pl.txt` | 1250 ||
| Portuguese (Brazil) | `lang_pt.txt` | 1252 || @EricPossato @PedroBittarBarao |
| Russian (Russia) | `lang_ru.txt` | 1251 || @dtruebin |
| Spanish (Neutral) | `lang_es.txt` | 1252 || @Avaruz |
| Swedish (Sweden) | `lang_sv.txt` | 1252 | @Sopor ||
| Turkish (Neutral) | `lang_tr.txt` | 1254 | @ileri ||