# ミニカーのまち

ブラウザで遊べる、テーブルの上のミニカーの町。ばしょの なまえを いれると、ほんものの 地図から 町を つくって 走れます。

遊ぶ: https://pocket-factory-jp.github.io/machi-mini/

## しくみ

- 場所の検索: [Nominatim](https://nominatim.org/)（OpenStreetMap）。1秒に1回まで、結果はブラウザに保存します。
- 道・建物・土地利用: [Overpass API](https://overpass-api.de/) から OpenStreetMap のデータを取得し、ブラウザの中で町を組み立てます。
- 坂（標高）と、地図にない建物の形: [国土地理院](https://maps.gsi.go.jp/development/ichiran.html)の標高タイル（DEM5A / DEM10B）とベクトルタイル。
- 航空写真（オン・オフできます）: 国土地理院のシームレス空中写真。
- 信号は 赤・黄・青に かわり、ほかの車は 赤で とまります。歩く人は 信号を まって、横断歩道を わたります（駅や お店の まわりは 人が おおめ）。
- 電柱と電線・ガードレール・白線・横断歩道・カーブミラー・ブロック塀は、地図の道や建物の位置にあわせて置いています。
- いま走っている場所の住所: 国土地理院の逆ジオコーダ（町名・丁目）と Nominatim（市区町村名）。50m 走るごとに1回だけ問い合わせます。
- 「ひこうき」を えらぶと、スピードを だして 空を とべます。コーン・ゴミ箱・段ボール・自転車は 車で おすと たおれたり ころがったり します。
- 「くるまを おりる」（E キー・スマホは「おりる」ボタン）で、くるまを とめて あるけます。じんじゃで おまいり（おみくじ）、おてらで かねを つく、おみせで かいもの、こうえんで くるりん。はじめて いった ばしょでは コインが もらえます。
- 取ってきたデータはブラウザの Cache Storage に保存し、同じ場所は2回目から通信しません。
- openstreetmap.org の「エクスポート」で作った `.osm` ファイルを読み込むこともできます。

## クレジット

- 地図データ © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)（ODbL）
- 標高・建物・航空写真: 国土地理院（[国土地理院コンテンツ利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)）
- 3Dモデル・効果音: [Kenney](https://kenney.nl)（CC0）
- 3D描画: [three.js](https://threejs.org)（MIT）
