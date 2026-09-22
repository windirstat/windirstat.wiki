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
4. Preserve placeholders such as `{}`, `{:.2}`, `%p`, `%n`, `\n`, and `\t`, and installer properties such as `[ProductName]`.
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
| Hindi (Neutral)                  | lang_hi.txt    |                   |                                |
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

The build script recognizes `lang_xx.txt` and `lang_xx-YY.txt`: a two-letter lowercase language code and an optional two-letter uppercase region. Other Windows-recognized locale filename formats require an update to `Build\Compress Strings.ps1` for built-in packaging, even if they load as external files.

External files are discovered at startup. Built-in files are combined into `lang_combined.bin` during the build. English strings provide the fallback for missing translations.

Use the current English file as the reference for strings covering multi-folder selection, search filters, visualization presets, File Watcher filtering, and other settings. Test with an executable built from the matching source revision.

## Installer Translations

MSI installer translations use `MSI_` entries in the same language files. Translate the dialog text while preserving property placeholders such as `[ProductName]`. `MSI_CULTURE`, `MSI_LCID`, and `MSI_CODEPAGE` are locale metadata, not text to translate; set them to the correct values when adding a language.

`setup\msi\make-multilingual.ps1` generates the installer language resources and embeds them during MSI packaging. The application language build excludes `MSI_` entries, so test both the application and the installer when changing installer text.

## Quality Checklist

- File encoding is in UTF-8 without BOM.
- Have a newline at the end of the file.
- Menus still have usable accelerators without conflicts in the same menu or dialog. Prefer existing mnemonics, then a shortcut match or a natural word initial.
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
- Run `Build Solution` once to regenerate `LangStrings.h` and the combined language resource. The pre-build script sorts and deduplicates language entries; review the diff before submitting it.