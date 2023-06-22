# Color code
カラーコードはMSXを意識したものが定義してあります。
| color code | name |
| --- | --- |
| 0 | 透明 |
| 1 | 黒 |
| 2 | 緑 |
| 3 | 明るい緑 |
| 4 | 暗い青 |
| 5 | 明るい青 |
| 6 | 暗い赤 |
| 7 | 水色 |
| 8 | 赤 |
| 9 | 明るい赤 |
| 10 | 黄色 |
| 11 | 明るい黄色 |
| 12 | 暗い緑 |
| 13 | 紫 |
| 14 | 灰色 |
| 15 | 白 |

# Class RGScreen

## Method
| method name | description | parameter | return |
| --- | --- | --- | --- |
| setSize(width, height) | 画面サイズの指定 | width 幅<br/>height 高さ | |
| getSize() | 画面サイズの指定取得 | | {'width':幅, 'height':高さ} |
| frameRate(fps) | フレームレートの指定 | fps 1秒当たりの画面表示回数(FPS) | |
| setBackGroundColor(c) | 背景色の指定 | c カラーコード | |
| setScale(scale) | 表示倍率の指定 | scale 表示する倍率 | |
| clear(scale) | 画面のクリア | mode クリアする種類<br/>&nbsp;&nbsp;0 (defailt) 全画面<br/>&nbsp;&nbsp;1 グラフィックのみ<br/>&nbsp;&nbsp;2 テキストのみ | |
| text(x, y, text) | テキストの描写 | x X座標<br/>y Y座標<br/>text 表示する文字列 | |
| pset(x, y, c) | 点(ドット)の描写 | x X座標<br/>y Y座標<br/>c カラーコード | |
| line(x1, y1, x2, y2, c) | 線の描写 | x1 始点X座標<br/>y1 始点Y座標<br/>x2 終点X座標<br/>y2 終点Y座標<br/>c カラーコード | |
| rect(x1, y1, x2, y2, c, f) | 四角形の描写 | x1 始点X座標<br/>y1 始点Y座標<br/>x2 終点X座標<br/>y2 終点Y座標<br/>c カラーコード<br/>f 塗りつぶし<br/>&nbsp;&nbsp;true 塗りつぶす<br/>&nbsp;&nbsp;false 塗りつぶさない | |
| circle(x, y, h, c, f) | 円の描写 | x 中心のX座標<br/>y 中心のY座標<br/>h 半径<br/>c カラーコード<br/>f 塗りつぶし<br/>&nbsp;&nbsp;true 塗りつぶす<br/>&nbsp;&nbsp;false 塗りつぶさない | |
| drawSpriteImage(sprite, x, y) | スプライトオブジェクトを画像として表示 | sprite スプライトオブジェクト<br/>x X座標<br/>y Y座標 | |
| addSprite(sprite, index) | スプライトオブジェクトをスクリーンへ追加 | sprite スプライトオブジェクト<br/>index スプライトの表示優先度<br/>&nbsp;&nbsp;大きいほど手前に表示されます。<br/>&nbsp;&nbsp;省略時は自動で採番されます。 | |
| removeSprite(sprite) | スプライトオブジェクトをスクリーンから削除 | sprite スプライトオブジェクト | |
| clearSprite() | スプライトオブジェクトをスクリーンから全て削除 | | |
| scanKey(key) | キーの押下状態をチェック | key 調査するキーの文字列またはコード<br/>&nbsp;&nbsp;指定する値はJavaScriptのキー入力関連のイベントで取得できる値に準拠します。| true 押下されている<br/>false 押下されていない |
| printFrameRate() | フレームレートを表示 |
| frameRateOff() | フレームレートを非表示 |

