  * [OPDS Spec 1.2](https://specs.opds.io/opds-1.2)
  * https://github.com/opds-community/awesome-opds
  * tested clients https://github.com/clach04/dir2opds/wiki

## OPDS Addresses

  * [Project Gutenberg](https://m.gutenberg.org/ebooks.opds/?format=opds)
  * [standard ebooks OPDS server](https://standardebooks.org/feeds/opds)
  * [Many Books
](http://manybooks.net/opds/index.php)
      * https://manybooks.net/opds/search?q=beowulf
  * [textos.info (Spanish)](https://www.textos.info/catalogo.atom)
  * [Gallica (French)](https://gallica.bnf.fr/opds)

## Sample URLs and documents

```
curl -v https://m.gutenberg.org/ebooks.opds/?format=opds -o gutenberg_opds_root.atom
curl -v https://m.gutenberg.org/ebooks/search.opds/?sort_order=release_date -o gutenberg_opds_latest.atom
curl -v https://www.gutenberg.org/ebooks/76153.opds -o gutenberg_opds_book_76153_stone_dragon.atom
```
------

TODO sample extracts and URLs https://github.com/clach04/webook_server/issues/4
  * Example book, [The stone dragon and other tragic romances - Gilchrist, Murray -- Project Gutenberg](https://www.gutenberg.org/ebooks/76153).
      * https://www.gutenberg.org/ebooks/76153.opds
  * https://standardebooks.org/ebooks/anonymous/gudrun/mary-pickering-nichols
      * eBook source https://github.com/standardebooks/anonymous_gudrun_mary-pickering-nichols
  * Beowulf
      * https://manybooks.net/titles/anonetext97bwulf11.html
      * https://manybooks.net/titles/tinkerc2594225942-8.html
      * Beówulf translation by James a harrison and Robert sharp
          * many books TODO
          * https://www.gutenberg.org/ebooks/9700
