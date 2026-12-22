# sumap

Translation catalogue checker tool: sumap validates message files across languages and finds the strings that will crash or confuse at run time.

## Typical damage

A translator renames `{count}` to `{nombre}` and the page throws when that sentence renders. A plural form required by Polish is absent. A string added last sprint exists only in English, so German users see a raw key.

## Running

```sh
sumap locales/
```

```
es.json  cart.items      placeholder {nombre} not in source {count}
pl.json  cart.items      missing plural category "few"
de.json  nav.settings    missing
fr.json  old.banner      not present in source, unused
ja.json  help.intro      identical to English (untranslated?)
```

## Formats

Nested and flat JSON, gettext PO, Android XML, Apple string catalogues and ICU MessageFormat are recognised. `--source en` chooses the reference language, and every other file is judged against it.

## What it verifies

Placeholders must match by name and type. Markup tags must be balanced and drawn from those in the source. Plural categories follow the Unicode locale rules for each language, which require six forms in Arabic and only one in Japanese. Leading and trailing spaces are compared, since they are often used to glue fragments together and are lost easily.

## Install

```sh
composer install
```

PHP 8.2. The plural data ships with the tool, so results do not depend on the system locale packages.

## Flags

| Flag | Meaning |
|---|---|
| `--max-length lengths.yml` | warn when a label will not fit its button |
| `--pseudo` | generate an accented, lengthened locale for layout review |
| `--fill` | add missing keys with empty values |
| `--glossary terms.csv` | require approved renderings of product names |

The pseudo locale is a cheap way to find hard coded English: anything on screen without accents never went through the catalogue.

## Exit codes

0 complete and consistent, 1 missing or suspicious entries, 2 errors that would fail at run time.

## Working with translators

Export findings per language with `--report es` and send that file back. Each entry carries the source string, the current translation and a plain description, with no jargon about parsers. Add context comments beside source strings; the tool warns about very short keys that lack them, because a lone word such as "Open" can be a verb or an adjective and translators cannot guess which.

## What it cannot judge

Meaning, tone and grammar are beyond it. A translation can pass every check and still say the wrong thing. Keep a reviewer who reads the language for anything customers will see on a payment screen.

## In the build

Run the check on every change to source strings. Failing only on run time errors keeps developers unblocked while translations catch up, and a weekly report of missing entries gives the language team a steady, predictable batch of work instead of a scramble before release. Pair it with the pseudo locale in a preview deployment, where layout problems are visible to anyone who clicks through.
