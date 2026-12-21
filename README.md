# Mapa gminy Karczew

Interaktywna mapa całej gminy miejsko-wiejskiej Karczew (TERYT 1417043), w stylu [Mapy Kałuszyna](https://github.com/BartoszTosz/Mapa_Kaluszyn/). Domyślnie widoczna jest nazwa miasta; nazwy wsi pojawiają się przy przybliżeniu. Obrysy budynków są pobierane dopiero przy bliższym widoku. Mapa nie zawiera zaawansowanej hipsometrii.

## Uruchomienie

Z katalogu repozytorium: `python3 -m http.server 8000`, a następnie otwórz `http://localhost:8000`. Do publikacji w GitHub Pages ustaw w **Settings → Pages** źródło **Deploy from a branch → main → / (root)**, jeżeli widoczność repozytorium oraz plan konta na to pozwalają.

## Źródła

- Granica gminy: [Państwowy Rejestr Granic, GUGiK](https://ogcapi.geoportal.gov.pl/res/ims/maps/PRG/apiFeatures/collections/GranicaGminy/items/ID-71635522-8fd7-4bfd-91a1-ba8a0ef031b4?f=html).
- Granica miasta, miejscowości i pozostałe warstwy wektorowe: [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), eksport danych przez Overpass z 21 grudnia 2026. Geometria warstw przycięta do granicy gminy. Obrysy budynków spakowane gzip.
- Cieniowanie: [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/), kafelki Terrarium pobierane przez mapę. Fonty: Open Sans przez OpenMapTiles.
- [Dokument gminy Karczew](https://bip.karczew.pl/fls/bip_pliki/2020_03/BIPF5A069C114C2A7Z/Uchwala_Nr_XXIX_236_2012.pdf#page=20) potwierdza trzy rezerwaty pokazane na mapie: Na Torfach, Wyspy Świderskie i Łachy Brzeskie.
