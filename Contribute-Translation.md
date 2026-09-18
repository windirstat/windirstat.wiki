# Translations

WinDirStat translations are plain UTF-8 text files in:

```text
windirstat\res\langs
```

Each file is named `lang_<locale>.txt`, for example `lang_de.txt`, `lang_fr.txt`, or `lang_zh-HK.txt`.

## Edit a Translation

1. Start from `windirstat\res\langs\lang_en.txt` or the existing translation file.
2. Keep each key name unchanged.
3. Translate only the text after the first `=`.
4. Preserve placeholders such as `{}`, `{:.2}`, `%p`, `%n`, `\n`, and `\t`.
5. Preserve accelerator markers such as `&` when the string is used in a menu or button.
6. Save the file as UTF-8.
7. Build or test with an external language file.

Example:

```text
IDS_MENU_SEARCH=&Search...
```

Only `&Search...` should be translated. The `IDS_MENU_SEARCH` key must stay the same.

## Test Without Rebuilding

WinDirStat can load external language files from the same folder as `WinDirStat.exe`.

To test a translation quickly:

1. Copy your translated file next to `WinDirStat.exe`.
2. Name it for the target locale, such as `lang_fr.txt`.
3. Start WinDirStat.
4. Open **Options > Settings > General**.
5. Select the matching language.
6. Restart WinDirStat when prompted.

For quick testing on any system, you can temporarily name the file `lang_en.txt`, select English, and restart. This overrides the built-in English resource from the application folder.

## Add or Update a Language

When adding a language, use a Windows-recognized locale name ([BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag)) in the file name. Examples include:

| Language Name                    | File Name      | Translator        | Contributors                   |
|:---------------------------------|:---------------|:------------------|:-------------------------------|
| Arabic (Neutral)                 | lang_ar.txt    | @Alhlhli          |                                |
| Czech (Czech Republic)           | lang_cs.txt    |                   | @PEERSOFTdev                   |
| Danish (Neutral)                 | lang_da.txt    |                   |                                |
| German (Germany)                 | lang_de.txt    |                   | @rk-pse @Minding000            |
| English (Neutral)                | lang_en.txt    |                   |                                |
| Spanish (Neutral)                | lang_es.txt    |                   | @Avaruz                        |
| Estonian (Neutral)               | lang_et.txt    |                   |                                |
| Finnish (Finland)                | lang_fi.txt    |                   |                                |
| French (France)                  | lang_fr.txt    |                   | @ebourg                        |
| Hindi (India)                    | lang_hi.txt    |                   |                                |
| Hungarian (Hungary)              | lang_hu.txt    |                   | @efi99                         |
| Italian (Italy)                  | lang_it.txt    |                   | @vittoso @bovirus              |
| Japanese (Neutral)               | lang_ja.txt    | @ShortArrow       |                                |
| Korean (Neutral)                 | lang_ko.txt    | @VenusGirl        |                                |
| Norwegian (Norway)               | lang_nb.txt    |                   | @TilKenneth                    |
| Dutch (Netherlands)              | lang_nl.txt    |                   | @BudsieBuds                    |
| Polish (Poland)                  | lang_pl.txt    |                   |                                |
| Portuguese (Brazil)              | lang_pt.txt    |                   | @EricPossato @PedroBittarBarao |
| Russian (Russia)                 | lang_ru.txt    |                   | @dtruebin                      |
| Slovenian                        | lang_sl.txt    | @anderlli0053     |                                |
| Swedish (Sweden)                 | lang_sv.txt    | @Sopor            |                                |
| Turkish (Neutral)                | lang_tr.txt    | @ileri            |                                |
| Ukrainian (Neutral)              | lang_uk.txt    | @korshunov-olexiy |                                |
| Chinese (Simplified, China)      | lang_zh.txt    |                   | @wcxu21                        |
| Chinese (Traditional, Hong Kong) | lang_zh-HK.txt | @harryytm         |                                |

External files are discovered at startup. Built-in files are combined into `lang_combined.bin` during the build.

## Quality Checklist

- File encoding is in UTF-8 without BOM.
- Have a newline at the end of the file.
- Menus still have usable accelerators.
- Dialog text fits inside controls.
- Placeholders are unchanged and in the correct order.
- Newlines are intentional.
- Technical terms are translated consistently.
- The app starts, opens settings, scans a folder, and shows the main views without missing text.

## Pull Request Checklist

Include:

- The updated `lang_<locale>.txt` file.
- A note about which language and locale were changed.
- Screenshots only when layout or fit is uncertain.
- Any translator credit you want listed in the change discussion.
- Make sure to run `Build Solution` once to trigger build script add new IDS to LangStrings.h and sort the newlines in the language files.