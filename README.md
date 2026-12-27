# blood-language-tags

A [Blood](https://github.com/anomalyco/blood) library and CLI that parses and canonicalizes BCP 47 language tags (RFC 5646), such as `en-US`, `zh-Hant-TW` or `sr-Latn-RS`. It reports the English names of the language, script and region, and adds or removes likely subtags.

It is a library first: other Blood code imports the `langtag` package. The `langtag` CLI is a thin wrapper around it. All data is compiled into the library, so it makes no network calls and reads no files at run time.

> **Blood is pre-alpha.** The language and its standard library change between releases with no backward compatibility before 1.0, so expect to update this code when you move to a newer toolchain. This repository is tested with **Blood 0.0.24**, pinned in `workspace.blood`.

## What it does

- **Parse** a tag into language, extlangs, script, region, variants, extensions and private use, following the RFC 5646 grammar. Grandfathered tags such as `i-klingon` are recognized whole. Malformed tags are refused with a problem code, the subtag at fault and its offset: `en--US`, `a`, `en_US`, `en-US-Latn`, duplicate variants or extension singletons, and tags longer than 255 characters.
- **Canonicalize** a tag (RFC 5646 section 4.5) with the IANA Language Subtag Registry: canonical case, extensions sorted by singleton, and registry replacements. The library reports each replacement it makes.
- **Name** languages, scripts, regions and variants in English, using CLDR names and falling back to the IANA description.
- **Check validity**: every subtag is registered (or in a private-use range), an extlang follows its registered prefix, and extension singletons are registered (`t` and `u`). It also gives advice on deprecated subtags and on variants used without their registered prefix.
- **Add and remove likely subtags** with the CLDR likelySubtags data (UTS #35). For example, `zh-TW` becomes `zh-Hant-TW`, `und-RU` becomes `ru-Cyrl-RU`, and `zh-Hant-TW` minimizes to `zh-TW`.

### Registry mappings covered

`canonicalize` applies every mapping in the bundled registry that has a Preferred-Value:

| Kind | Count | Examples |
|---|---|---|
| Grandfathered tags | the 21 of 26 that have a Preferred-Value; `i-default`, `i-enochian`, `i-mingo`, `zh-min` and `cel-gaulish` are kept | `zh-hakka` → `hak`, `i-klingon` → `tlh`, `art-lojban` → `jbo`, `en-GB-oed` → `en-GB-oxendict` |
| Redundant tags | the 25 of 67 that have a Preferred-Value, even when extensions or private use follow; the rest, such as `zh-Hant`, are already canonical | `sgn-BR` → `bzs`, `zh-cmn-Hans` → `cmn-Hans`, `sgn-US-u-co-phonebk` → `ase-u-co-phonebk` |
| Extlangs | all, when the language matches the extlang's Prefix | `zh-yue` → `yue`, `ar-aao` → `aao` |
| Language subtags | all 112 with a Preferred-Value | `iw` → `he`, `in` → `id`, `ji` → `yi`, `jw` → `jv`, `mo` → `ro` |
| Region subtags | all six | `BU` → `MM`, `DD` → `DE`, `FX` → `FR`, `TP` → `TL`, `YD` → `YE`, `ZR` → `CD` |
| Variant subtags | the one there is | `heploc` → `alalc97` |

The registry has no script replacements. Subtags with no Preferred-Value, such as `no`, `sh` and `tl`, are kept.

## Build

You need the Blood toolchain and Clang 16 or newer (for `blood build`).

```sh
ver=0.0.24
curl -fsSLO "https://raw.githubusercontent.com/anomalyco/blood/v$ver/tools/install/install.sh"
sh install.sh --version "$ver"
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build langtag_cli.main -o ./langtag-bin
sh tools/smoke.sh ./langtag-bin
```

The `langtag/` directory is the library package, so the binary is built as `langtag-bin`. Copy or rename it anywhere: the data is compiled in.

The pin is in `workspace.blood` (`toolchain: "0.0.24"`). Blood switches to the pinned toolchain, and offers to download it when it is missing. Set `BLOOD_TOOLCHAIN=X.Y.Z` to try another release; Blood refuses a pin older than the oldest version a newer toolchain supports unless `BLOOD_TOOLCHAIN` is set.

## Use the library

Add the `langtag` package from this repository to your `package.blood`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "langtag"
            source: .Git { url: "https://github.com/coreyhaines31/blood-language-tags.git", branch: "main", path: "langtag" }
            caps: []
        }
    ]
}
```

Then run `blood pkg lock`. The library needs no host capabilities (`caps: []`).

```blood
namespace app

test "language tags" {
    let t = langtag.parse("zh-Hant-TW")?
    assert t.language == "zh" && t.script == "Hant" && t.r#region == "TW"

    assert langtag.canonical("EN-latn-us")? == "en-Latn-US"
    assert langtag.canonical("iw")? == "he"
    assert langtag.canonical("zh-hakka")? == "hak"

    let info = langtag.info("sr-Latn-RS")?
    assert info.display_name == "Serbian (Latin, Serbia)"

    assert langtag.language_name("de") == .Some("German")
    assert langtag.script_name("Cyrl") == .Some("Cyrillic")

    let max = langtag.maximize(langtag.parse("zh-TW")?) ?? langtag.Tag {}
    assert max.to_str() == "zh-Hant-TW"

    let bad = try langtag.parse("en_US")
    if bad is .Err(e) {
        assert e.problem.code() == "bad_character"
    }
}
```

`region` is a keyword in Blood, so the region field is written `t.r#region`.

The main functions:

| Function | Returns |
|---|---|
| `langtag.parse(str) -> Tag fails { BadTag }` | subtags in canonical case, with no mappings applied |
| `langtag.is_well_formed(str) -> bool` | whether `parse` succeeds |
| `Tag.to_str() -> str` | the tag as a string |
| `langtag.canonicalize(Tag) -> Canonical` | the canonical tag and a `Vec<Change>` of replacements |
| `langtag.canonical(str) -> str fails { BadTag }` | parse, then the canonical tag as a string |
| `langtag.language_name`, `script_name`, `region_name`, `variant_name` | `Option<str>` English name for a subtag (any case) |
| `langtag.display_name(Tag) -> str` | such as `German (Switzerland, Traditional German orthography)` |
| `langtag.check(Tag) -> Vec<Issue>`, `langtag.is_valid(Tag) -> bool` | registry checks |
| `langtag.maximize(Tag)`, `langtag.minimize(Tag)` | `Option<Tag>` with likely subtags added or removed |
| `langtag.describe(Tag) -> Info`, `langtag.info(str) -> Info fails { BadTag }` | all of the above at once |
| `langtag.iana.find_language`, `find_extlang`, `find_script`, `find_region`, `find_variant`, `find_legacy` | `Option<langtag.iana.Record>` raw registry entries |

## Use the CLI

```
langtag parse TAG [--json]      split TAG into its subtags
langtag canonical TAG [--json]  canonical form, with IANA registry mappings applied
langtag info TAG [--json]       canonical form, English names, likely subtags, registry checks
langtag validate TAG [--json]   exit 0 when TAG is valid under the IANA registry, else 1
langtag maximize TAG [--json]   add likely subtags (CLDR)
langtag minimize TAG [--json]   remove likely subtags (CLDR)
langtag version [--json]        library and data versions
langtag --help
```

Exit status is **0** for success, **1** for a malformed or invalid tag (or when maximize or minimize has no result), and **2** for a usage error such as an unknown command or option, or a missing or extra tag. With `--json`, every result and error is one JSON object on stdout. Without it, errors go to stderr.

```console
$ langtag parse zh-Hant-TW
tag:             zh-Hant-TW
kind:            langtag
language:        zh
script:          Hant
region:          TW

$ langtag canonical EN-latn-us
en-Latn-US

$ langtag info sr-Latn-RS
tag:             sr-Latn-RS
canonical:       sr-Latn-RS
name:            Serbian (Latin, Serbia)
language:        sr (Serbian)
script:          Latn (Latin)
region:          RS (Serbia)
maximized:       sr-Latn-RS
minimized:       sr-Latn
valid:           yes

$ langtag parse zh-Hant-TW --json
{"ok":true,"input":"zh-Hant-TW","parsed":{"tag":"zh-Hant-TW","kind":"langtag","language":"zh","extlangs":[],"script":"Hant","region":"TW","variants":[],"extensions":[],"private_use":[]}}

$ langtag canonical zh-hakka --json
{"ok":true,"input":"zh-hakka","canonical":"hak","changes":[{"kind":"grandfathered","from":"zh-hakka","to":"hak"}]}

$ langtag parse en_US --json; echo "exit $?"
{"ok":false,"error":"bad_character","message":"'_' at offset 2 is not allowed; separate subtags with '-'","input":"en_US","subtag":"_","index":2}
exit 1
```

## Limits of v1

- Underscores are refused (`en_US`). Convert them to `-` before parsing if your input uses them.
- Tags longer than 255 characters are refused. RFC 5646 sets no limit.
- Extension contents are not validated. The `u` and `t` subtags (such as `u-ca-gregory`) are parsed and lowercased, but their keys and values are not checked against CLDR, and no Unicode locale canonicalization (UTS #35 Annex C) is done. For example, CLDR aliases such as `sh` → `sr-Latn` are not applied, because the IANA registry gives `sh` no Preferred-Value.
- Suppress-Script is reported but not applied: `en-Latn` stays `en-Latn`. The extlang form (RFC 5646 section 4.5, "extlang form") is not offered.
- Names are English only. Compound CLDR names such as "American English" for `en-US` are not used; `display_name` builds "English (United States)".
- `maximize` returns nothing for private-use-only tags, for grandfathered tags with no Preferred-Value, and for languages CLDR has no likely subtags for.
- The CLI takes one tag per call.
- The data is a snapshot. Rerun the generator to update it (see below).

## Data

The data is compiled into `langtag/data/iana.blood` and `langtag/data/cldr.blood`. Each table is a sorted, tab-separated raw string that the library binary-searches. The two files total about 330 KB. Their sources and licenses are recorded in [`langtag/data/NOTICE`](langtag/data/NOTICE) and [`langtag/data/DATA-LICENSE`](langtag/data/DATA-LICENSE). The data keeps its own license and is not covered by this project's MIT license.

| File | Source | Version | License |
|---|---|---|---|
| `iana.blood` | [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) | File-Date 2026-12-19 | Public domain under CC0 1.0, per the [IANA and IETF joint statement](https://www.iana.org/help/licensing-terms) of 10 November 2021 |
| `cldr.blood` | [Unicode CLDR](https://github.com/unicode-org/cldr-json/tree/49.1.0) English language, script, territory and variant names, and `likelySubtags.json` | CLDR 49.1.0 | [Unicode License v3](https://www.unicode.org/license.txt) (SPDX `Unicode-3.0`) |

No ISO standards text is included. Private-use ranges (`qaa..qtz`, `Qaaa..Qabx`, `QM..QZ`, `XA..XZ`) are encoded as rules in code.

To update the data:

```sh
sh tools/fetch_data.sh       # downloads into .cache/upstream (needs the network)
python3 tools/gen_data.py    # rewrites langtag/data/iana.blood and cldr.blood
blood test
```

Change the CLDR release in both scripts together, and update the versions in `NOTICE` and this README.

## License

MIT. Copyright (c) 2026 Corey Haines. See [LICENSE](LICENSE). The bundled data keeps its own licenses, listed above.

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-countries](https://github.com/coreyhaines31/blood-countries): normalizes country names and codes to ISO 3166 codes and lists states and provinces
- [blood-units](https://github.com/coreyhaines31/blood-units): converts and formats length, mass, volume, temperature, and data sizes
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-recurrence](https://github.com/coreyhaines31/blood-recurrence): parses an iCalendar RRULE and lists the dates it produces
- [blood-file-types](https://github.com/coreyhaines31/blood-file-types): identifies a file from its leading bytes and extension and returns the MIME type
- [blood-slugs](https://github.com/coreyhaines31/blood-slugs): turns a title into a URL slug, including accents and non-Latin scripts
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
- [blood-test-data](https://github.com/coreyhaines31/blood-test-data): generates fake names, emails, addresses, and dates from a seed
