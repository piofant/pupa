---
name: pupa
description: Найти, куда сходить в Петербурге или Москве, по живой афише Пупы — телесные и тактильные практики, джемы и квартирники, импро и театр, тишина и медитации, выставки, танцы, круги, лекции. Используй, когда просят «куда сходить», «что сегодня / на выходных», «найди джем / импро / чайную церемонию / экстатик», «подбери на вечер вдвоём», «бесплатное на неделе» в Петербурге или Москве.
---

# Пупа — живая афиша Петербурга и Москвы

Данные — открытый каталог `https://piofant.github.io/pupa/events.json`. Он обновляется несколько раз в день и весит около 1 МБ: скачай один раз за разговор.

Если подключён MCP-сервер `pupa` (тулы `search_events`, `get_event`, `pupa_overview`), бери его, а не этот файл.

## Формат каталога

```
{ "today": "YYYY-MM-DD",
  "cats":  [{"id","emoji","title","hint"}],          // категории
  "cities": { "spb": {"name": "Петербург", "events": [...]},
              "msk": {"name": "Москва",    "events": [...]} } }
```

Событие: `key` (id), `title`, `date` (YYYY-MM-DD), `time` (HH:MM или null), `place`, `price`, `cats` (id категорий), `about`, `link` (источник), `signup_url`, `author`, `adult` (18+), `image`.

Категории: `body` Тактильное, `music` Джемы, `theatre` Театр и импро, `calm` Тишина, `art` Выставки, `dance` Движение, `craft` Творчество, `circles` Разговоры, `watch` Лекции.

## Как искать

```bash
curl -s https://piofant.github.io/pupa/events.json -o /tmp/pupa.json
python3 - <<'EOF'
import json, datetime as dt
d = json.load(open('/tmp/pupa.json'))
today = dt.datetime.now(dt.timezone(dt.timedelta(hours=3))).date().isoformat()   # время — московское
for e in d['cities']['msk']['events']:                                       # или 'spb'
    if e['date'] >= today and 'theatre' in e['cats'] and not e.get('adult'):
        print(e['date'], e.get('time') or '', e['title'], '|', e.get('place') or '', '|', e.get('price') or '',
              '| https://piofant.github.io/pupa/e/%s/' % e['key'])
EOF
```

Правила:
- Прошедшие даты отбрасывай. «Сегодня» считай по Москве.
- События 18+ (`adult: true`) показывай, только если человек явно о них просит.
- Одна и та же серия (одинаковое название и место) встречается на разные даты. Покажи ближайшую дату, а остальные упомяни одной строкой.
- По умолчанию упорядочивай по дате, затем по категориям в порядке body → music → theatre → calm → art → остальные.

## Как отвечать человеку

- На событие — 1–2 строки: дата и время, название, место, цена и ссылка `https://piofant.github.io/pupa/e/<key>/`. Эта ссылка открывает карточку в Пупе, а в мессенджерах у неё красивое превью.
- Если есть `signup_url`, это ссылка на запись. `link` — первоисточник.
- Если ничего не нашлось, предложи соседние даты или категории. Не выдумывай события, которых нет в каталоге.

Сайт: https://piofant.github.io/pupa/ · бот в Telegram: https://t.me/pupa_agent
