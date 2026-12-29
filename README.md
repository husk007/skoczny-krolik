# 🐰 Skoczny Królik

Przeglądarkowa gra typu *endless runner*: królik biegnie przez kolejne zwariowane krainy i przeskakuje przeszkody. Plansze generują się losowo w trakcie biegu, każda kraina ma własną fizykę, przeszkody i melodię.

Cała gra to jeden plik `index.html` – bez bibliotek, bez instalacji, bez serwera.

## Jak zagrać

- **Lokalnie:** pobierz `index.html` i otwórz go w przeglądarce.
- **Online (GitHub Pages):** *Settings → Pages → Deploy from a branch → `main` / root*. Gra będzie pod adresem `https://husk007.github.io/skoczny-krolik/`.

## Sterowanie

| Klawisz | Akcja |
|---|---|
| Spacja / ↑ / W | Skok (drugi raz w powietrzu = podwójny skok; dłuższe trzymanie = wyższy skok) |
| ↓ / S | Kucnięcie; w powietrzu szybkie lądowanie; w Cyrku hamuje odbijanie |
| P | Pauza |
| M | Dźwięk wł./wył. |
| Spacja / Enter | Start i ponowna gra |

### Telefon i tablet

Gra działa na ekranach dotykowych. Najwygodniej gra się w poziomie: przy pierwszym stuknięciu gra przechodzi na pełny ekran i próbuje obrócić go poziomo (Android).

| Gest / przycisk | Akcja |
|---|---|
| Stuknięcie w ekran lub przycisk ⬆ | Skok (dwa stuknięcia = podwójny skok, przytrzymanie = wyższy skok) |
| Przytrzymanie ⬇ | Kucnięcie |
| ⏸ / 🔊 | Pauza / dźwięk |

Gdy przełączysz się do innej aplikacji, gra sama się zatrzymuje.

## Zasady

- Start z 3 życiami (maks. 5). Po trafieniu królik przez chwilę miga i jest nietykalny.
- Punkty rosną z dystansem. Marchewka: +50 (w krainie z mnożnikiem więcej), serduszko: +1 życie.
- Gra stopniowo przyspiesza i częściej wystawia podwójne przeszkody.
- Rekord zapisuje się w przeglądarce (`localStorage`).

## Krainy

Nowa kraina co 700 m, po jedenastej wracają od początku.

| # | Kraina | Specjalna zasada | Przeszkody |
|---|---|---|---|
| 1 | Łąka Marchewkowa | – | krzaki, jeże, krety |
| 2 | Grzybowy Las | – | muchomory, pnie, ślimaki |
| 3 | Kuchnia Babci | – | garnki, kot, wazony |
| 4 | Pustynia Sałatowa | – | kaktusy, węże |
| 5 | Kosmiczna Grządka | 🪶 niska grawitacja | UFO, meteory, kosmici |
| 6 | Lodowa Kraina | – | bałwany, sople, pingwiny |
| 7 | Pierścienie Saturna | 🪨 wysoka grawitacja – niskie skoki | kamienie, meteory, kosmici |
| 8 | Wietrzne Wzgórza | 💨 wiatr z przodu – wolniej, w locie cofa | owce, latawce, krzaki |
| 9 | Tornado od Tyłu | 🌪 wiatr w plecy – szybciej, punkty ×2 | pachołki, balony, kamienie |
| 10 | Podwodna Marchewkownia | 🫧 powolne opadanie | meduzy, ryby, kamienie |
| 11 | Trampolinowy Cyrk | 🤸 sprężysta podłoga | balony, pachołki, wazony |

Więcej szczegółów technicznych: [docs/TECHNICZNE.md](docs/TECHNICZNE.md).

---

⟨·⟩ huSk — wykonane przez **huSk Labs**
