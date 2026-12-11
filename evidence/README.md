# Пакет доказательств: клоакинг pgduma.ru и продвижение SLOT123

Папка содержит материалы, зафиксированные **11.12.2026 (21:15–23:35 МСК)**, по факту подмены содержимого официального сайта Пензенской городской Думы (pgduma.ru) для поискового робота Googlebot и размещения на подменённой странице рекламы азартных игр «SLOT123».

## С чего начать

1. **Otchet_FSB_2026-12-11.txt** — готовое заявление-отчёт: обстоятельства, схема, предварительная квалификация, перечень приложений и просьбы. Перед подачей заполните поля в квадратных скобках (ФИО, адрес, контакты, почтовый адрес УФСБ).
2. **evidence-log.txt** — журнал фиксации: методика, перечень файлов, SHA-256, ограничения.
3. **SHA256SUMS.txt** — контрольные суммы; проверка: `shasum -a 256 -c SHA256SUMS.txt` (из этой папки).

## Ключевая связка (что доказывает пакет)

| Файл | Что показывает |
|---|---|
| 00_pgduma_normal.jpg | Тот же URL pgduma.ru при обычном браузере — легитимный раздел «Новости» |
| 01_pgduma_cloaked_googlebot_2026-12-11T19-43-00-681Z.png | **Тот же URL** с User-Agent Googlebot — подменённая страница SLOT123 (клоакинг) |
| 01_pgduma_cloaked_googlebot.html | HTML подменённой страницы, полученный от pgduma.ru |
| 02_slot123_landing.jpg, 02b_slot123_landing_headline.jpg | Лендинг rulebender.zeltopia.com: бренд SLOT123, DAFTAR, кнопка Chat |
| 03_slot123_landing_full.html | Полный исходный код лендинга: ссылки на kualitas123.com и LiveChat licence/16961703 |
| 05_kualitas123.png, 11_soul_slot123new.png | kualitas123.com и soul.slot123new.com — страницы блокировки Cloudflare (403) |
| 06_kueleker_buzz.png | Хост статики/баннеров кампании («Kueleker CDN») |
| 07_cdn_lupacarigambar_logo.png | Логотип SLOT123 с cdn.lupacarigambar.com |
| 08_meubelkayumurah_pics.png | Сторонний сайт мебели, используемый как хранилище картинок казино |
| 09_cuttly_rtptokek.png | Сокращённая ссылка cutt.ly/rtptokek, заблокированная сервисом как подозрительная |
| 10_http_headers_and_dns.txt | HTTP-заголовки и DNS всех доменов, включая редирект kualitas123.com → soul.slot123new.com |
| 12_zeltopia_whois_rdap.txt | WHOIS/RDAP домена zeltopia.com: регистратор, даты, NS, IP, скрытые данные владельца |
| 13_zeltopia_subdomains.txt | Поддомены zeltopia.com по Certificate Transparency (22 имени) |
| 14_jakarta_zeltopia.png, 15_shukaku_zeltopia.png | Соседние поддомены zeltopia.com с теми же страницами SLOT123 (DAFTAR/LOGIN/LIVE CHAT 24/7) |
| 16_passive_osint.txt | Пассивная сетевая разведка по всем доменам: DNS, WHOIS/RDAP, CT, публичная база Shodan InternetDB, ASN. Без активного сканирования |

Цепочка: **pgduma.ru (клоакинг) → rulebender.zeltopia.com (SLOT123) → kualitas123.com → soul.slot123new.com**, чат поддержки — **LiveChat licence 16961703**, картинки — kueleker.buzz, cdn.lupacarigambar.com, meubelkayumurah.pics.

## Владелец zeltopia.com

Публично не раскрыт: в WHOIS Registrant Organization — `Dynadot, LLC` (США), остальные данные `REDACTED FOR PRIVACY`. Регистратор — Hosting Concepts B.V. d/b/a Registrar.eu (Openprovider), `abuse@registrar.eu`. Текущая регистрация — 24.06.2026 (домен с историей с 2010 г.), DNS — Cloudflare, корень отдаёт HTTP 522. По Certificate Transparency у домена 22 имени-поддомена (apatu, beatdown, dewa11kiw, jakarta, rulebender, shukaku, tepukol и др.) — это «ферма» дорвей-страниц; jakarta и shukaku отдают те же страницы SLOT123.

## Как читать материалы

- Сначала сравните 00 и 01: это один и тот же адрес, разница только в User-Agent (ключевое доказательство клоакинга).
- Затем 02/03: куда ведёт подменённая страница и как выглядит лендинг.
- 05–11 и 10_http_headers_and_dns.txt — инфраструктура: хостинги, редиректы, CDN, сокращённая ссылка.
- Проверить целостность: `shasum -a 256 -c SHA256SUMS.txt` — все строки должны быть `OK`.

## Ограничения фиксации

- Виджет чата `secure.livechatinc.com/licence/16961703/v2/open_chat.cgi` в сети фиксации не отрисовывается (CDN закрывает загрузку модулей, `ERR_CONNECTION_CLOSED`), поэтому скриншот окна чата отсутствует; ссылка зафиксирована в 03_slot123_landing_full.html.
- Часть баннеров лендинга не отобразилась из-за блокировки сторонних CDN.
- kualitas123.com и soul.slot123new.com отдают страницу блокировки Cloudflare для IP фиксации (это и зафиксировано).
- Скриншоты не редактировались; HTML сохранён как получен от сервера (лендинг собран по HTTP Range из-за обрыва длинных ответов).
