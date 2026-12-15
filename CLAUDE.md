# CLAUDE.md — Kamila_Augustyn

Strona-wizytówka Kamili Augustyn: jeden plik `index.html` (HTML/CSS/JS bez zależności i bez
builda). **Najpierw przeczytaj [README.md](README.md)** — struktura, panel administracyjny,
pochodzenie zdjęć.

## Komendy

```bash
npx serve .        # albo po prostu otwórz index.html w przeglądarce
```

## Zasady

- **Wersja do publikacji to tylko `index.html`.** `koncepty/` to historia decyzji projektowych,
  nie kod produkcyjny — nie poprawiaj tam niczego przy zmianach strony.
- **Strona nie wysyła żadnych zapytań do zewnętrznych serwerów** (font Archivo Black leży
  w `fonts/`). Nie dodawaj CDN-ów, Google Fonts ani skryptów z zewnątrz. Podzbiór `latin-ext`
  jest niezbędny — niesie polskie znaki.
- Panel admina (⚙ albo `#admin`) zapisuje wszystko w `localStorage` jednej przeglądarki; PIN
  to zabezpieczenie wyłącznie po stronie klienta. Nie opisuj go jako ochrony danych.
- **`zdjecia/` nie trafia do repo** (`.gitignore`) — miniatury o niepewnej licencji. Do `img/`
  wolno dodać tylko zdjęcia faktycznie używane przez stronę.
