# 玉兄弟 ブラウザ版

2004年に D 言語（SDL + OpenGL）で作ったゲーム「玉兄弟 ver.0.3」を、HTML5 Canvas と JavaScript に移植したものです。
`index.html` をブラウザで開くだけで遊べます。ビルドは要りません。

- 操作：左クリック（または X）で回転、右クリック（または Z）でジャンプ、Space でタイトルに戻る、C でクラシック表示の切り替え
- 元のソース（MAIN.D、SCENE0〜5、BALL.D、gamescenebase.d）の物理計算、得点計算、制限時間、ランク評価をそのまま移しています

## ファイル

- `index.html`：ゲーム本体（CSS と JavaScript を含みます）
- `fonts/mikachan-subset.woff2`：みかちゃんフォント（ゲームで使う文字だけを含むサブセット）
- `FONT-LICENSE.md`：フォントの利用条件
- `.nojekyll`：GitHub Pages で Jekyll の処理を止めるための空ファイル

Programmed by Ozy in 2004.
