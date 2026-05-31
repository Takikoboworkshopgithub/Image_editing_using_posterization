# Advanced Hand-Drawn Filter

ブラウザ上で動作する、リアルタイム手描き風画像フィルタです。

Canvas API を用いて画像をピクセル単位で処理し、

* エッジ検出
* ポスタリゼーション
* 彩度調整
* 明るさ補正

を組み合わせることで、イラスト風・手描き風の表現を生成します。

---

# Demo

画像をアップロードすると、右側にフィルタ適用後の画像が表示されます。

* Original : 元画像
* Filtered : 加工後画像

---

# Features

## リアルタイム画像処理

スライダーを操作すると即座に再描画されます。

```js
requestAnimationFrame(() => {
    render();
});
```

---

## エッジ検出

近傍画素の輝度差を利用して輪郭線を生成しています。

```js
edge =
    Math.abs(lum(iL) - lum(iR)) +
    Math.abs(lum(iU) - lum(iD));
```

---

## ポスタリゼーション

色数を減らし、セル画風の表現を作っています。

```js
Math.round((value / 255) * (poster - 1))
```

---

## 彩度調整

RGB を一度グレースケールへ射影し、補間によって彩度を変更しています。

```js
gray + (r - gray) * sat
```

---

# Parameters

| Parameter | Description |
| --------- | ----------- |
| 輪郭線の太さ    | エッジ強度を増幅    |
| 色の単純化     | 色数を削減       |
| 明るさ補正     | 全体の輝度補正     |
| 彩度        | 色の鮮やかさ      |

---

# Technologies

* HTML5
* CSS3
* JavaScript
* Canvas API

---

# Performance

大きすぎる画像では描画コストが急増するため、

```js
const maxDim = 1200;
```

として長辺サイズを制限しています。

画像処理は O(width × height) の計算量になります。

---

# Usage

## 1. Clone

```bash
git clone https://github.com/Takikoboworkshopgithub/Image_editing_using_posterization.git
```

---

## 2. Open

`index.html` をブラウザで開いてください。

サーバ不要で動作します。

---

# Future Improvements

* Sobel Filter の導入
* Gaussian Blur によるノイズ低減
* WebGL / GPU acceleration
* アニメーションGIF対応
* レイヤー合成
* WASMによる高速化

---

# License

MIT License
