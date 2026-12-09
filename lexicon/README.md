# Lexicons

The notebook downloads both lexicons from their original repositories; they are not redistributed here.

- **SentiStrength_ID** - Wahid, D.H., Azhari, S.N. (2016). Peringkasan sentimen esktraktif di Twitter menggunakan
  Hybrid TF-IDF dan Cosine Similarity. *IJCCS* 10(2):207-218. doi:10.22146/ijccs.16625.
  Source: https://github.com/masdevid/sentistrength_id
- **Colloquial Indonesian Lexicon** - Salsabila et al. (2018), IALP. Source: https://github.com/nasalsabila/kamus-alay

## Modification
Five SentiStrength_ID entries that act as discourse particles or question words in colloquial comments were set to 0
before labelling: `kok` (-2), `mana` (-4), `tuh` (-2), `doang` (-2), `cuma` (-2). No other entry was changed
(1,724 scored words remain).
