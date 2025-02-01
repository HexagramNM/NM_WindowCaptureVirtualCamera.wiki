# NM_WindowCaptureに含まれるAPI

NM_WindowCapture.dllを読み込むと使用できるAPIをまとめています。

工事中


## ウィンドウキャプチャを制御する基盤オブジェクト（`NM_WindowCapture`オブジェクト）の生成、削除

<details>
<summary>
<b><code>CreateWindowCaptureObject</code>: 基盤オブジェクトを生成する</b>
</summary>

<br> 

受け取ったオブジェクトのポインタは、主に他の関数の引数に渡します。ポインタを渡すことで、そのオブジェクトに対して処理を行います。
 
**文法**

C++

```C++
NM_WindowCapture *CreateWindowCaptureObject(HWND baseHwnd);
```

C#

```C#
IntPtr CreateWindowCaptureObject(IntPtr baseHwnd);
```

**引数**

- `baseHwnd`: このオブジェクトに関連付けられるウィンドウのウィンドウハンドル。
  指定されたウィンドウは`NM_WindowCapture`でピッカーを開く際に、ピッカーに紐づけられます。
  通常は`NM_WindowCapture`を制御するGUIウィンドウのウィンドウハンドルを渡します。

**返り値**

生成された`NM_WindowCapture`オブジェクトのポインタ

-----

</details>

<details>
<summary>
<b><code>DeleteWindowCaptureObject</code>: 基盤オブジェクトを削除する</b>
</summary>

<br>

生成した`NM_WindowCapture`オブジェクトを削除します。ツールを閉じるタイミングで呼び出してください。

**文法**

C++

```C++
void DeleteWindowCaptureObject(NM_WindowCapture *windowCaptureObj);
```

C#

```C#
void DeleteWindowCaptureObject(IntPtr captureWindowObj);
```

**引数**

- `windowCaptureObj`: 削除する`NM_WindowCapture`オブジェクトのポインタ

-----

</details>


## キャプチャするウィンドウの設定や情報取得


## キャプチャウィンドウのトリミングや表示の制御


## 仮想カメラの制御
