DASHBOARD WEBGIS TORA

Struktur:
- index.html : dashboard utama (Leaflet + Proj4js melalui CDN)
- data/      : 8 file GeoJSON sumber, tetap terpisah dan tidak diubah

Menjalankan:
1. Ekstrak folder WebGIS_TORA_Modern.
2. Buka terminal pada folder tersebut.
3. Jalankan: python -m http.server 8000
4. Buka http://localhost:8000

Alternatif: gunakan ekstensi Live Server pada VS Code.
Jangan membuka index.html langsung dengan file:// karena browser memblokir fetch() lokal.
Koneksi internet diperlukan untuk memuat library CDN, font, dan basemap OpenStreetMap.

Catatan teknis:
GeoJSON menggunakan EPSG:23834 (DGN95 / Indonesia TM-3 zone 48.2). Koordinat asli dan atribut tidak ditulis ulang; salinan geometri ditransformasikan ke EPSG:4326 hanya untuk dirender Leaflet. Perhitungan statistik spasial tetap memakai koordinat sumber.
