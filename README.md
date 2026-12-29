# camerarius

Data for the book «Joachim Camerarius, Symbolorum et emblematum centuriae, 1605» of https://github.com/nfhours/library.
Published via GitHub Pages: https://nfhours.github.io/camerarius/

Source scans (public domain): Cornell University Library (centuries I and II) and Duke University Libraries (centuries III and IV) via Internet Archive; emblem III, 97: Herzog August Bibliothek Wolfenbüttel. The Flattery medallion is from the French Ripa, *Iconologie*, 1677.

## Структура
- `book.json`: паспорт книги, надписи и страница «Книга» на трёх языках (`ui`), размеры картинок
- `entries.json`: 400 эмблем: подпись, слово-смысл, объяснение, история (у 14), девиз; ru / en / fr
- `text/<язык>-<часть>.json`: двустишие и полный текст Камерария; грузится отдельно, когда открыта эмблема
- `img/<id>.webp`: гравюра в полном размере, бумага прозрачна; `thumb/<id>.webp`: 400 px для списков
- `kniga/`: титулы четырёх частей, разворот, медальон Рипы
- `lib-thumb.webp`: миниатюра для библиотеки

Сборка: `tools/build_camerarius.py` в nfhours/library. Править здесь руками не нужно: следующая сборка перезапишет.

## Место издания
Города в данных нет намеренно. На титуле стоит только «Typis Voegelinianis» (типография Фёгелина), а каталоги расходятся: Корнелл и BHL пишут Лейпциг, Музей изящных искусств в Бостоне пишет Гейдельберг. Поэтому указан только год, 1605.
