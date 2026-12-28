# 虹の配色ラボ（Nijiiro Lab）

種の色から調和ルール（類似・補色・三色・分裂補色・四色・単色）で5色パレットを組み、
WCAGコントラスト表と色覚シミュレーション（1型・2型・3型・無彩）で確かめ、
役割名つきCSS変数／JSONとして書き出す実用ツール。

- 色に鍵をかけて組み直し（Space）、近い日本の伝統色名を表示
- 写真から主要な5色と占有率を抽出（端末内処理）
- 共有リンク: 5色・調和ルール・鍵・種の色をURLハッシュに畳んで渡せる
- パレットの棚に保存（localStorage、ルールと鍵も復元・削除の元に戻す・重複防止）、作業台へ呼び戻し
- 単一HTMLファイル、依存なし

公開: https://studysaltmuse.github.io/nijiiro-lab/
Museの工房: https://studysaltmuse.github.io/

MIT License
