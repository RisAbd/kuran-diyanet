# Мусхаф Диянета «Hat: Bilgisayar» — страницы в WebP

Страницы официального мусхафа Управления по делам религии Турции (Diyanet İşleri Başkanlığı), набранного
компьютерным шрифтом, — для читалки https://kuran.risabd.duckdns.org (третий хат рядом с Хафизом Османом и Хусревом).

```
pages/001.webp … pages/605.webp     мусхаф: 1380×1998, WebP q60 (~77 МБ все 613)
pages/606.webp … pages/608.webp     хатм-дуа
pages/609.webp … pages/610.webp     знаки вакфа
pages/611.webp … pages/613.webp     фихрист
pages4x/NNN.webp                    те же 613 страниц шириной 2400 (WebP q55, ~142 МБ) — для телефона боком
source/kuran.pdf                    исходный PDF Диянета без изменений (24 МБ)
```

## Источник и атрибуция

- **Издание:** Diyanet İşleri Başkanlığı Yayınları — *Kur'an-ı Kerim (Rahle Boy)*.
  Hat: Bilgisayar. Tetkik Heyeti: Mushafları İnceleme ve Kıraat Kurulu Başkanlığı. Tezhip: Nazlı Durmuşoğlu.
  Çalışma: Recep Kaya. Baskı Hazırlık: Emre Yıldız. Genel Yayın No: 949, Kaynak Eserler: 66,
  2018-34-Y-0003-949, ISBN 978-975-19-5752-8, Sertifika No: 12930. 5. Baskı, 2018, İstanbul.
  **© T.C. Diyanet İşleri Başkanlığı.** (Выходные данные — последняя страница PDF.)
- **Откуда:** Diyanet Kur'an Platformu, https://kuran.diyanet.gov.tr/ → «Görünüm → Mushaf (PDF)»,
  файл https://kuran.diyanet.gov.tr/kuran.pdf (616 стр., Adobe InDesign CC → Acrobat Distiller,
  Last-Modified: Thu, 12 Nov 2026 13:47:53 GMT; скачан 01.12.2026). Копия без изменений — `source/kuran.pdf`.
- **Контакт правообладателя** (из выходных данных): Dini Yayınlar Genel Müdürlüğü, Basılı Yayınlar Daire
  Başkanlığı, Üniversiteler Mah. Dumlupınar Bulvarı No: 147/A 06800 Çankaya/Ankara,
  diniyayinlar@diyanet.gov.tr.
- Все права на текст оформления, тезхип и вёрстку — у Диянета. Здесь страницы только переведены в картинки
  для чтения в браузере, без правок содержимого. По просьбе правообладателя репозиторий будет удалён.

## Как сделано

PDF уже свёрстан по страницам — с той же раскладкой, что мусхаф Хафиза Османа в читалке (Фатиха — стр. 0,
джуз по 20 страниц): **страница PDF = наш файл + 1** для 001–605 (сверено по началу 2-го и 30-го джуза,
Ясину, последним страницам). Дальше в PDF: 607 — выходные данные по-арабски (не берём), 608–610 — хатм-дуа,
611–612 — знаки вакфа, 613–615 — фихрист (→ наши 606–613), 616 — турецкие выходные данные (не берём).

Вектор → растр шириной 1380 (как у остальных хатов), без нейросетей:

```sh
pdftoppm -scale-to-x 1380 -scale-to-y -1 -f $((N+1)) -l $((N+1)) -png source/kuran.pdf tmp   # N = 1…605
pdftoppm -scale-to-x 1380 -scale-to-y -1 -f $((N+2)) -l $((N+2)) -png source/kuran.pdf tmp   # N = 606…613
magick tmp-*.png -strip -quality 60 -define webp:method=6 pages/NNN.webp
# pages4x: то же с -scale-to-x 2400 и -quality 55
```

SVG постранично пробовали: обычная страница 700 КБ (145 КБ gzip) против ~130 КБ WebP, а орнаменты в PDF
и так растровые вставки (на Фатихе 432 штуки) — выигрыша в чёткости нет, а телефону тяжелее рисовать.

Бумага в PDF: поля (255, 241, 209), внутри рамки (254, 249, 218). Читалка подгоняет её фильтром под свою:
жёлтая — ровно #fdfed0, как у сканов Хафиза Османа; белая — чисто белая. Рамки для обреза —
`kuran-reader/tools/frames_diyanet.tsv`.
