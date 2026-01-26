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

> [!NOTE]
> The WinDirStat project uses these `.txt` files during development, but the `.bin` files of the same name are generated from them as part of the build process for use to compile the binary executables.

| Language Name                    | File Name        | Translator        | Contributor                    |
|:---------------------------------|:-----------------|:------------------|:-------------------------------|
| Chinese (Simplified, China)      | `lang_zh.txt`    |                   |                                |
| Chinese (Traditional, Hong Kong) | `lang_zh-HK.txt` | @harryytm         |                                |
| Czech (Czech Republic)           | `lang_cs.txt`    |                   | @PEERSOFTdev                   |
| Danish (Neutral)                 | `lang_da.txt`    |                   |                                |
| Dutch (Netherlands)              | `lang_nl.txt`    |                   | @BudsieBuds                    |
| English (Neutral)                | `lang_en.txt`    |                   |                                |
| Estonian (Neutral)               | `lang_et.txt`    |                   |                                |
| Finnish (Finland)                | `lang_fi.txt`    |                   |                                |
| French (France)                  | `lang_fr.txt`    |                   | @ebourg                        |
| German (Germany)                 | `lang_de.txt`    |                   | @rk-pse                        |
| Hungarian (Hungary)              | `lang_hu.txt`    |                   | @efi99                         |
| Italian (Italy)                  | `lang_it.txt`    |                   | @vittoso                       |
| Ukrainian (Neutral)              | `lang_uk.txt`    | @korshunov-olexiy |                                |
| Japanese (Neutral)               | `lang_ja.txt`    | @ShortArrow       |                                |
| Korean (Neutral)                 | `lang_ko.txt`    | @VenusGirl        |                                |
| Norwegian (Norway)               | `lang_no.txt`    |                   | @TilKenneth                    |
| Polish (Poland)                  | `lang_pl.txt`    |                   |                                |
| Portuguese (Brazil)              | `lang_pt.txt`    |                   | @EricPossato @PedroBittarBarao |
| Russian (Russia)                 | `lang_ru.txt`    |                   | @dtruebin                      |
| Slovenian                        | `lang_sl.txt`    | @anderlli0053     |                                |
| Spanish (Neutral)                | `lang_es.txt`    |                   | @Avaruz                        |
| Swedish (Sweden)                 | `lang_sv.txt`    | @Sopor            |                                |
| Turkish (Neutral)                | `lang_tr.txt`    | @ileri            |                                |
