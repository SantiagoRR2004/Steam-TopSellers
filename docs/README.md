# Steam Top Sellers

A repository for collecting and storing the daily 100 top-selling products on Steam. It doesn't include the free-to-play games and it uses the <https://store.steampowered.com/search/results/?filter=globaltopsellers&hidef2p=1&json=1> endpoint.

It was initially created to obtain a list of popular games for the project [MITEX-Steam](https://github.com/SantiagoRR2004/MITEX-Steam).

## Data files

- [`topSellers.csv`](../topSellers.csv) – Daily ranking; each row contains a date and ranks 1–100.
- [`topSellers.json`](../topSellers.json) – Mapping of Steam app IDs to product names. It has multiple subsections:
  - [`videogames.json`](../videogames.json) – Classified video games.
  - [`dlcs.json`](../dlcs.json) – Classified downloadable content.
  - [`music.json`](../music.json) – Classified music products.
  - [`hardware.json`](../hardware.json) – Classified Steam hardware products.
