# ミニカーのまち

ブラウザで遊べる、テーブルの上のミニカーの町。ばしょの なまえを いれると、ほんものの 地図から 町を つくって 走れます。

遊ぶ: https://pocket-factory-jp.github.io/machi-mini/

## しくみ

- 場所の検索: [Nominatim](https://nominatim.org/)（OpenStreetMap）。1秒に1回まで、結果はブラウザに保存します。
- 道・建物・土地利用: [Overpass API](https://overpass-api.de/) から OpenStreetMap のデータを取得し、ブラウザの中で町を組み立てます。
- 坂（標高）と、地図にない建物の形: [国土地理院](https://maps.gsi.go.jp/development/ichiran.html)の標高タイル（DEM5A / DEM10B）とベクトルタイル。
- 取ってきたデータはブラウザの Cache Storage に保存し、同じ場所は2回目から通信しません。
- openstreetmap.org の「エクスポート」で作った `.osm` ファイルを読み込むこともできます。

## クレジット

- 地図データ © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)（ODbL）
- 標高・建物: 国土地理院（[国土地理院コンテンツ利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)）
- 3Dモデル・効果音: [Kenney](https://kenney.nl)（CC0）
- 3D描画: [three.js](https://threejs.org)（MIT）
