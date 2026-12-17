# apertium-rif

Monolingual Apertium morphological transducer and constraint grammar skeleton for **Tarifit** (`rif`, `rif_Latn`).

- **Tagset**: aligned with `amazigh-tagset-v1.md` (verbs & clitics `<pers><nb><genre>`, nouns `<genre><nb><état>`, `<pret_neg>` vs `<neg>`).
- **Script**: Latin (`rif_Latn`, UTF-8 NFC). Optional Neo-Tifinagh (`rif_Tfng`) via a separate `Latn <-> Tfng` transducer.
- **Candidate open corpora**: `jamalinu/tarifit-spanish-public-services`, `jamalinu/tarifit-catalan-public-services`, `jamalinu/tarifit-pbc-corpus`.
- **License**: GPL-3.0-or-later.
- **Status**: Initial compilable skeleton (ready for verified corpus-backed entries).

## Build

./autogen.sh
make
