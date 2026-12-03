# allomastav

- `index.html` – Állomásközel: település központja és a legközelebbi vasútállomás távolsága, státuszok, zónák.
- `jarasok.html` – 174 járásszékhely: funkcionális vonzáskörzet (modell), autó/busz/vonat eljutás, busz+vonat együttes járási kategória, busz–vonat párhuzamosság, vonat–busz csatlakozás (MÁV-csoport + BKK GTFS), ráhordási potenciál, vasútvonalak használata az állomás–központ távolsággal súlyozva; óvodák, középiskolák, kórházak és rendelők a térképen; a teljes OSM-vasúthálózat (nagyvasút, HÉV, kisvasút) egységes jelöléssel.

Adatfájlok: `allomastav_jarasok_v1.json`, `allomastav_vonalak_v1.geojson`, `allomastav_funkcionalis_v1.geojson`, `allomastav_jaras_hatarok_v1.geojson`, `allomastav_halozat_v1.geojson` (OSM vasúthálózat), `allomastav_parhuzamos_v1.geojson` (busz–vonat párhuzamosság a közúthálózaton), `allomastav_intezmenyek_v1.json` (óvoda, középiskola, kórház, rendelő; OSM + TEIR, a középiskola- és rendelőszám alsó becslés), `allomastav_allomas_busz_v1.json` (állomásonként a közeli buszmegállók és minden vonat melletti busz-csatlakozás időzítése).
Források: MÁV-csoport busz-GTFS (2026-12-03), 2026/27-es vasúti menetrendkönyv v1201, OpenStreetMap (2026-12-01), TEIR 2025.
