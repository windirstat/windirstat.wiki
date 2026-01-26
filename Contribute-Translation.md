# Codes for the Representation of Names of Languages
* https://www.loc.gov/standards/iso639-2/php/code_list.php

# Testing your translations

WinDirStat can load external language files placed in the application folder, allowing you to test your translations without needing to recompile the source code.

This method works with any language code that is **built into WinDirStat**, but for simplicity and ease of testing, you only need to rename your translated file to target the **English** setting.

### Steps to Test Your File

1.  **Preparation:** Rename your completed translation file to `lang_en.txt`.
2.  **Placement:** Place the `lang_en.txt` file into the same directory as the `WinDirStat.exe` file (the application's main folder).
3.  **Configure:** Launch WinDirStat, go to **Options** → **Settings** → **General**, and ensure the **Language** dropdown is set to **English**.
4.  **Verification:** **Restart WinDirStat.** The application will now check the folder, find the external `lang_en.txt` file, load your translated text, and use it instead of the internal English resource.

> [!NOTE]
> Although any language code supported by the built-in languages (e.g., `lang_de.txt`, `lang_fr.txt`) would technically work if the corresponding language is selected in the settings, using `lang_en.txt` ensures the simplest and most consistent testing process across all installations.

# Localization File Name to Language Mapping

This document provides a comprehensive overview of the file-to-language mapping of the existing localization files as defined in the `windirstat\langs.rc` resource file. These localization files are used by WinDirStat to locate and load the correct embedded localization file data for each language, please ensure all strings and UI elements are correctly translated, WinDirStat would fallback using the string entries  in English (Neutral) if there is missing entries in the localization file.

The localization files are located in the `windirstat\res\langs\` directory of the repository.

**Note:** The WinDirStat project uses these `.txt` files during development, but the `.bin` files of the same name are generated from them as part of the build process for use to compile the binary executables.

| Language Name                    | File Name        | Code Page | Translator  | Contributor                    |
|:---------------------------------|:-----------------|:----------|:------------|:-------------------------------|
| Chinese (Simplified)             | `lang_zh.txt`    | 936       |             |                                |
| Chinese (Traditional, Hong Kong) | `lang_zh-HK.txt` | 950       | @harryytm   |                                |
| Czech (Czech Republic)           | `lang_cs.txt`    | 1250      |             | @PEERSOFTdev                   |
| Dutch (Netherlands)              | `lang_nl.txt`    | 1252      |             | @BudsieBuds                    |
| English (Neutral)                | `lang_en.txt`    | 1252      |             |                                |
| Estonian (Neutral)               | `lang_et.txt`    | 1257      |             |                                |
| Finnish (Finland)                | `lang_fi.txt`    | 1252      |             |                                |
| French (France)                  | `lang_fr.txt`    | 1252      |             | @ebourg                        |
| German (Germany)                 | `lang_de.txt`    | 1252      |             | @rk-pse                        |
| Hungarian (Hungary)              | `lang_hu.txt`    | 1250      |             | @efi99                         |
| Italian (Italy)                  | `lang_it.txt`    | 1252      |             | @vittoso                       |
| Japanese (Neutral)               | `lang_ja.txt`    | 932       | @ShortArrow |                                |
| Korean (Neutral)                 | `lang_ko.txt`    | 949       | @VenusGirl  |                                |
| Norwegian (Norway)               | `lang_no.txt`    | 1252      |             | @TilKenneth                    |
| Polish (Poland)                  | `lang_pl.txt`    | 1250      |             |                                |
| Portuguese (Brazil)              | `lang_pt.txt`    | 1252      |             | @EricPossato @PedroBittarBarao |
| Russian (Russia)                 | `lang_ru.txt`    | 1251      |             | @dtruebin                      |
| Spanish (Neutral)                | `lang_es.txt`    | 1252      |             | @Avaruz                        |
| Swedish (Sweden)                 | `lang_sv.txt`    | 1252      | @Sopor      |                                |
| Turkish (Neutral)                | `lang_tr.txt`    | 1254      | @ileri      |                                |

[!TIPS]