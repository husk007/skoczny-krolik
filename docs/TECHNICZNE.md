# Dokumentacja techniczna

## Architektura

Gra to jeden plik HTML z elementem `<canvas>` 960×480 i skryptem w czystym JavaScript. Grafika jest rysowana kodem (kształty Canvas 2D), dźwięk syntezowany przez Web Audio API – brak zewnętrznych plików.

Pętla `frame()` działa na `requestAnimationFrame`: w stanie `play` wywołuje `update()`, potem rysuje tło, znajdźki, przeszkody, królika, cząsteczki, napisy i HUD.

Stany gry: `menu`, `play`, `pause`, `over`.

## Najważniejsze elementy kodu

| Element | Rola |
|---|---|
| `BIOMES` | Lista krain: nazwa, kolory nieba i ziemi, fizyka, typy przeszkód, dekoracje, komunikat, etykieta |
| `reset()` | Ustawia stan początkowy biegu |
| `update()` | Fizyka, ruch przeszkód, kolizje, punkty, zmiana krainy, muzyka |
| `spawn()` | Losuje przeszkodę z puli bieżącej krainy, czasem drugą (combo) i znajdźkę |
| `bg()` | Tło z paralaksą i dekoracjami krainy |
| `drawObs()` / `drawRabbit()` / `drawItem()` | Rysowanie obiektów |
| `hud()` / `screen()` | Interfejs i ekrany menu/pauzy/końca |
| `tone()` / `SFX` / `music()` | Synteza dźwięku, efekty i melodia krainy |
| `huskMark()` | Znak huSk na ekranie startowym i końcowym |

## Pola krainy (`BIOMES`)

| Pole | Znaczenie |
|---|---|
| `grav` | Grawitacja (0.9 normalnie, 0.45 Kosmos, 1.6 Saturn, 0.35 woda) |
| `jump` | Mnożnik siły skoku (domyślnie 1) |
| `wind` | −1 wiatr z przodu, 1 w plecy; zmienia prędkość o ±40% i przesuwa królika w locie |
| `mult` | Mnożnik punktów |
| `water` | Ogranicza prędkość opadania |
| `bounce` | Podłoga odbija królika (trzymanie ↓ hamuje) |
| `obs` | Typy przeszkód |
| `deco` | Styl tła |
| `tag` | Etykieta zasady wyświetlana u góry ekranu |

## Generowanie plansz

- Kraina zależy od dystansu: `Math.floor(dist / 700)`, cyklicznie po wszystkich krainach.
- Odstęp między przeszkodami: `max(38, 95 − dist/300) + losowo 0–60` klatek.
- Szansa na podwójną przeszkodę: 15% plus do 25% wraz z dystansem.
- Prędkość: `min(16, 6 + dist/1500)` × modyfikator wiatru.

## Jak dodać nową krainę

1. Dopisz obiekt do tablicy `BIOMES` (pola jak wyżej).
2. Nowy typ przeszkody: dodaj rozmiar w słowniku w `spawn()`, ewentualnie do listy `fly` (latające), i rysowanie w `drawObs()` (`case"nazwa":`).
3. Nowy styl tła: dodaj gałąź `b.deco==="nazwa"` w `bg()`.

## Zgodność

Nowoczesne przeglądarki desktopowe (Chrome, Edge, Firefox, Safari). Wymaga klawiatury. Dźwięk startuje po pierwszym naciśnięciu klawisza (wymóg przeglądarek).

---

⟨·⟩ huSk Labs
