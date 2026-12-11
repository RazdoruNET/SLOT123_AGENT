# SLOT123_AGENT — материалы проверки клоакинга pgduma.ru

Пакет фиксации от **11.12.2026 (21:15–23:35 МСК)**: официальный сайт Пензенской городской Думы `pgduma.ru` отдаёт поисковому роботу Googlebot подменённую страницу с рекламой азартных игр «SLOT123», тогда как обычным посетителям показывается штатный раздел новостей. Это клоакинг.

Материалы собраны по запросу пользователя для приложения к заявлению в правоохранительные органы. Скриншоты не редактировались, HTML сохранён как получен от сервера, контрольные суммы SHA-256 приведены в журнале.

## Навигация: что открыть и зачем

| Файл | Назначение |
|---|---|
| [evidence/Otchet_FSB_2026-12-11.txt](evidence/Otchet_FSB_2026-12-11.txt) | **Главный документ.** Заявление-отчёт: обстоятельства, схема, инфраструктура, предварительная правовая квалификация, перечень приложений, просьбы. Перед подачей заполните поля в `[квадратных скобках]` |
| [evidence/README.md](evidence/README.md) | Краткая навигация внутри пакета доказательств: что в каком файле, как проверять целостность |
| [evidence/evidence-log.txt](evidence/evidence-log.txt) | Журнал фиксации: методика, среда, перечень всех файлов и их SHA-256, ограничения |
| [evidence/SHA256SUMS.txt](evidence/SHA256SUMS.txt) | Контрольные суммы; проверка одной командой (см. ниже) |
| [SLOT123_evidence_2026-12-11.zip](SLOT123_evidence_2026-12-11.zip) | Архив всего пакета evidence/ (1,6 МБ) — удобно приложить к заявлению |
| [SLOT123_evidence_2026-12-11.zip.sha256](SLOT123_evidence_2026-12-11.zip.sha256) | SHA-256 архива |

## Доказательства (папка evidence/)

| Файл | Что показывает |
|---|---|
| [00_pgduma_normal.jpg](evidence/00_pgduma_normal.jpg) | URL pgduma.ru при обычном браузере — легитимный раздел «Новости» |
| [01_pgduma_cloaked_googlebot_2026-12-11T19-43-00-681Z.png](evidence/01_pgduma_cloaked_googlebot_2026-12-11T19-43-00-681Z.png) | **Тот же URL** с User-Agent Googlebot — подменённая страница SLOT123 (ключевое доказательство) |
| [01_pgduma_cloaked_googlebot.html](evidence/01_pgduma_cloaked_googlebot.html) | HTML подменённой страницы, полученный от pgduma.ru |
| [02_slot123_landing.jpg](evidence/02_slot123_landing.jpg), [02b_slot123_landing_headline.jpg](evidence/02b_slot123_landing_headline.jpg) | Лендинг rulebender.zeltopia.com: бренд SLOT123, DAFTAR, кнопка Chat |
| [03_slot123_landing_full.html](evidence/03_slot123_landing_full.html) | Полный исходник лендинга: ссылки на kualitas123.com и LiveChat `licence/16961703` |
| [05_kualitas123.png](evidence/05_kualitas123.png), [11_soul_slot123new.png](evidence/11_soul_slot123new.png) | kualitas123.com и soul.slot123new.com — блокировка Cloudflare (403) |
| [06_kueleker_buzz.png](evidence/06_kueleker_buzz.png) | Хост статики/баннеров кампании |
| [07_cdn_lupacarigambar_logo.png](evidence/07_cdn_lupacarigambar_logo.png) | Логотип SLOT123 с cdn.lupacarigambar.com |
| [08_meubelkayumurah_pics.png](evidence/08_meubelkayumurah_pics.png) | Сторонний сайт мебели, используемый как хранилище картинок казино |
| [09_cuttly_rtptokek.png](evidence/09_cuttly_rtptokek.png) | Сокращённая ссылка cutt.ly/rtptokek, заблокированная сервисом |
| [10_http_headers_and_dns.txt](evidence/10_http_headers_and_dns.txt) | HTTP-заголовки и DNS всех доменов, включая редирект kualitas123.com → soul.slot123new.com |
| [12_zeltopia_whois_rdap.txt](evidence/12_zeltopia_whois_rdap.txt) | WHOIS/RDAP домена zeltopia.com: регистратор, даты, NS, IP, скрытые данные владельца |
| [13_zeltopia_subdomains.txt](evidence/13_zeltopia_subdomains.txt) | Поддомены zeltopia.com по Certificate Transparency (22 имени) |
| [14_jakarta_zeltopia.png](evidence/14_jakarta_zeltopia.png), [15_shukaku_zeltopia.png](evidence/15_shukaku_zeltopia.png) | Соседние поддомены zeltopia.com с теми же страницами SLOT123 (DAFTAR/LOGIN/LIVE CHAT 24/7) |
| [16_passive_osint.txt](evidence/16_passive_osint.txt) | Пассивная разведка по всем доменам: DNS, WHOIS/RDAP, CT, ASN, публичная база Shodan InternetDB (без сканирования портов) |

## Зафиксированная цепочка

```
pgduma.ru/news/            (клоакинг: Googlebot видит SLOT123)
   └─ rulebender.zeltopia.com          лендинг SLOT123 (AMP)
        ├─ kualitas123.com/daftar|login|beranda
        │     └─ soul.slot123new.com   (HTTP 307 → 403 Cloudflare)
        ├─ secure.livechatinc.com/licence/16961703/v2/open_chat.cgi   чат поддержки
        └─ ассеты: kueleker.buzz, cdn.lupacarigambar.com, meubelkayumurah.pics
   └─ cutt.ly/rtptokek                 сокращённая ссылка (заблокирована cutt.ly)
```

**Владелец zeltopia.com:** публично не раскрыт — в WHOIS `Registrant Organization: Dynadot, LLC` (США), остальные данные `REDACTED FOR PRIVACY`. Регистратор — Hosting Concepts B.V. d/b/a Registrar.eu (Openprovider), `abuse@registrar.eu`; текущая регистрация 24.06.2026 (домен с историей с 2010 г.), DNS Cloudflare, корень отдаёт HTTP 522. По Certificate Transparency — 22 имени-поддомена (apatu, beatdown, dewa11kiw, jakarta, rulebender, shukaku и др.), то есть это «ферма» дорвей-страниц; jakarta и shukaku отдают те же страницы SLOT123. Подробнее — раздел 2.1 отчёта и файлы 12–15.

## Как читать материалы

1. Сравните **00** и **01** — один и тот же адрес, разница только в User-Agent. Это и есть клоакинг.
2. **02/02b/03** — куда ведёт подменённая страница и как устроен лендинг (в HTML видна ссылка на LiveChat № 16961703).
3. **05–11** и **10_http_headers_and_dns.txt** — инфраструктура: хостинги, редиректы, CDN, сокращённая ссылка.
4. Проверьте целостность (см. ниже) и прочитайте ограничения в [evidence/README.md](evidence/README.md).

## Проверка целостности

```bash
cd evidence
shasum -a 256 -c SHA256SUMS.txt        # все строки должны быть OK
cd ..
shasum -a 256 SLOT123_evidence_2026-12-11.zip
```

Ожидаемый SHA-256 архива на момент сборки:
`4a43f939cda1e7aab56bc65ac0178c2d5ca91d3b1b99c420c98ac4c9a41e2321`

Если файлы в `evidence/` менялись после сборки архива, хеш архива изменится — пересоберите ZIP и обновите `.sha256`.

## Как воспроизвести ключевой эффект

```bash
# обычный браузер — официальная страница
curl -sL -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 Chrome/131.0 Safari/537.36" \
  "https://www.pgduma.ru/news/?%2Fnews%2F=&PAGEN_1=682" | grep -c "SLOT123"      # ожидается 0

# Googlebot — подменённая страница
curl -sL -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" \
  "https://www.pgduma.ru/news/?%2Fnews%2F=&PAGEN_1=682" | grep -c "SLOT123"      # ожидается >0
```

## Перед подачей заявления

- Заполните в [отчёте](evidence/Otchet_FSB_2026-12-11.txt) ФИО, дату рождения, адрес регистрации, телефон, e-mail и почтовый адрес УФСБ (в документе стоит пометка «уточнить»).
- Распечатайте отчёт и журнал; скриншоты можно приложить распечаткой или на носителе.
- Приложите ZIP-архив; укажите его SHA-256 (файл `.sha256` рядом).
- Копии имеет смысл направить в прокуратуру Пензенской области, УМВД России по Пензенской области и Роскомнадзор (для блокировки) — это отражено в отчёте.

## Ограничения

- Виджет чата LiveChat в сети фиксации не отрисовывается (`cdn.livechatinc.com` закрывает загрузку модулей, `ERR_CONNECTION_CLOSED`), поэтому скриншота окна чата нет; ссылка зафиксирована в `03_slot123_landing_full.html`.
- Часть баннеров лендинга не отобразилась из-за блокировки сторонних CDN.
- `kualitas123.com` и `soul.slot123new.com` отдают страницу блокировки Cloudflare для IP фиксации — это и зафиксировано.
- Лендинг `rulebender.zeltopia.com` собран по HTTP Range-запросам: сервер обрывает длинные ответы; байты склеены в исходном порядке.
- Материалы отражают состояние на 11.12.2026; со временем ресурсы могут измениться.

## Примечание

Документы носят информационный характер и не являются юридической консультацией. Правовая квалификация в отчёте предварительная; окончательно её определяет орган, проводящий проверку.
