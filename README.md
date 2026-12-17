# apertium-rif

Apertium monolingual morphological transducer and Constraint Grammar package for **Tarifit / Riffian** (`rif`, `rif_Latn`).

The package is designed for rule-based morphological analysis and generation. Lexical additions require an attested source, explicit provenance, and regression tests.

## Status

This repository is an initial compilable skeleton. It is ready for verified corpus-backed entries, but no corpus source is imported automatically.

The package follows the current Amazigh tagset design. The present codebase uses the tag conventions documented in [`amazigh-tagset-v1`](https://github.com/kabyle-specs/kabyle-specs.github.io/blob/main/specs/amazigh-tagset-v1.md). The full canonical tag migration is planned for a future major version.

## Language and script

- Language: Tarifit / Riffian
- ISO 639-3 code: `rif`
- Default variety: `rif_Latn`
- Script: Latin
- Encoding: UTF-8 with NFC-normalized text
- Optional Neo-Tifinagh support: `rif_Tfng`, implemented through a separate Latin–Tifinagh transducer

## Verified source policy

The [Tatoeba Tarifit collection](https://tatoeba.org/en/sentences/show_all_in/rif/none/none/indifferent) currently contains approximately 4,969 sentences. It is used for coverage analysis, candidate discovery, and evaluation. Tatoeba currently reports no Tarifit sentences with audio. Each processed item must retain its Tatoeba sentence ID, language code, contributor, direct or indirect translation status, reliability status, and license information.

Tatoeba data exports provide sentence IDs, language codes, and text. The general sentence data license is [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/), with some sentences also available under CC0. The applicable license must be preserved for every derived dataset.

The general [English Wiktionary Tarifit category](https://en.wiktionary.org/wiki/Category:Tarifit_language) and its `rif:` topic categories provide lexical candidates. There is no confirmed dedicated `rif.wiktionary.org` project. Wiktionary entries must be extracted with their page title, `rif` language section, part of speech, definitions, citations, revision metadata, and attribution. They are reviewed candidates rather than automatic grammatical analyses.

There is no confirmed active dedicated Tarifit Wikipedia edition. The [English Wikipedia article on Tarifit](https://en.wikipedia.org/wiki/Tarifit) and the [Rif article](https://en.wikipedia.org/wiki/Rif) provide background information and terminology, not a Tarifit-language corpus. The [request for a Tarifit Wikipedia](https://meta.wikimedia.org/wiki/Requests_for_new_languages/Wikipedia_Tarifit) records the language-edition proposal.

The existing candidate corpus references include:

- [`jamalinu/tarifit-spanish-public-services`](https://huggingface.co/datasets/jamalinu/tarifit-spanish-public-services)
- [`jamalinu/tarifit-catalan-public-services`](https://huggingface.co/datasets/jamalinu/tarifit-catalan-public-services)
- [`jamalinu/tarifit-pbc-corpus`](https://huggingface.co/datasets/jamalinu/tarifit-pbc-corpus)

These datasets require language and variety verification before use. Generic Amazigh data must not be assigned to `rif` without explicit provenance.

No source is imported directly into the lexicon. Every accepted entry must be reviewed, normalized to the project orthography, assigned an analysis and generation behavior, and covered by regression tests.

## Build

Install the Apertium, HFST, CG3, lexd, and GNU Autotools dependencies required by the package. Then run:

```bash
./autogen.sh
make
```

## Testing

Run the package tests with:

```bash
make test
```

When adding a lexical entry or morphological rule, test both analysis and generation. Add positive regression tests for accepted forms and negative tests for forms that must not be generated.

## Development rules

- Preserve UTF-8 NFC normalization.
- Keep source variety and provenance with every corpus-derived candidate.
- Do not add an unknown corpus form solely because it occurs once.
- Prefer explicit paradigms and rule-based analyses over corpus-specific exceptions.
- Keep internal lexd classes separate from public Apertium tags.
- Add regression tests with every accepted lexical or morphological change.

## License

GPL-3.0-or-later. See [`COPYING`](COPYING).
