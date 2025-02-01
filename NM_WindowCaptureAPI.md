# NM_WindowCaptureに含まれるAPI

NM_WindowCapture.dllを読み込むと使用できるAPIをまとめています。

工事中

<div id="Index"></div>

## 目次
- `NM_WindowCapture`オブジェクトの生成、削除
  - [`CreateWindowCaptureObject`: ウィンドウキャプチャを制御する基盤オブジェクトを生成する](#CreateWindowCaptureObject)

- キャプチャするウィンドウの設定や情報取得

- キャプチャウィンドウのトリミングや表示の制御

- 仮想カメラの制御

<div id="CreateWindowCaptureObject"></div>

## `NM_WindowCapture`オブジェクトの生成、削除

### `CreateWindowCaptureObject`: ウィンドウキャプチャを制御する基盤オブジェクトを生成する

受け取ったオブジェクトのポインタは、主に他の関数の引数に渡します。ポインタを渡すことで、そのオブジェクトに対して処理を行います。

#### 文法

C++

```C++:
NM_WindowCapture *CreateWindowCaptureObject(HWND baseHwnd);
```

C#

```
IntPtr CreateWindowCaptureObject(IntPtr baseHwnd)
```


#### 引数

- `baseHwnd`: このオブジェクトに関連付けられるウィンドウのウィンドウハンドル。
  指定されたウィンドウは`NM_WindowCapture`でピッカーを開く際に、ピッカーに紐づけられます。
  通常は`NM_WindowCapture`を制御するGUIウィンドウのウィンドウハンドルを渡します。

#### 返り値

生成された`NM_WindowCapture`オブジェクトのポインタ

[目次に戻る](#Index)
