# NM_WindowCaptureに含まれるAPI

NM_WindowCapture.dllを読み込むと使用できるAPIをまとめています。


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

  C#でWPFのツールを開発している場合、メインウィンドウのクラスで以下のように呼び出すことで、`helper.Handle`でメインウィンドウのウィンドウハンドルを取得できます。

  ```C#
  var helper = new System.Windows.Interop.WindowInteropHelper(this);
  var captureObj = NM_WindowCapture.CreateWindowCaptureObject(helper.Handle);
  ```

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
void DeleteWindowCaptureObject(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: 削除する`NM_WindowCapture`オブジェクトのポインタ

-----

</details>


## キャプチャするウィンドウの設定や情報取得

<details>
<summary>
<b><code>OpenWindowPicker</code>: キャプチャするウィンドウを選択するためのピッカーを起動する</b>
</summary>

<br> 

ピッカーを開き、ウィンドウが選択された場合は、キャプチャするウィンドウが切り替えられます。ウィンドウが選択されると即座にキャプチャが開始されます。
 
**文法**

C++

```C++
void OpenWindowPicker(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
void OpenWindowPicker(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ピッカーを開く`NM_WindowCapture`オブジェクトのポインタ

-----

</details>


<details>
<summary>
<b><code>SetTargetWindowForCapture</code>: ウィンドウハンドルから直接キャプチャするウィンドウを指定する</b>
</summary>

<br> 

キャプチャしたいウィンドウハンドルを渡すことで、そのウィンドウをキャプチャするように設定されます。ウィンドウが設定されると、即座にキャプチャが開始されます。
 
**文法**

C++

```C++
void SetTargetWindowForCapture(NM_WindowCapture* windowCaptureObj, HWND hwnd);
```

C#

```C#
void SetTargetWindowForCapture(IntPtr windowCaptureObj, IntPtr hwnd);
```

**引数**

- `windowCaptureObj`: キャプチャするウィンドウを設定する`NM_WindowCapture`オブジェクトのポインタ

- `hwnd`: キャプチャするウィンドウのウィンドウハンドル。

  C#でWPFのツールを開発している場合、メインウィンドウのクラスで以下のように呼び出すことで、`helper.Handle`でメインウィンドウのウィンドウハンドルを取得できます。

  ```C#
  var helper = new System.Windows.Interop.WindowInteropHelper(this);
  var captureObj = NM_WindowCapture.CreateWindowCaptureObject(helper.Handle);
  ```

-----

</details>


<details>
<summary>
<b><code>IsCapturing</code>: 現在ウィンドウをキャプチャしているかを判定</b>
</summary>

<br> 

**文法**

C++

```C++
bool IsCapturing(IntPtr windowCaptureObj);
```

C#

```C#
bool IsCapturing(NM_WindowCapture* windowCaptureObj);
```

**引数**

- `windowCaptureObj`: 判定する`NM_WindowCapture`オブジェクトのポインタ

**返り値**

現在ウィンドウをキャプチャしている場合は`true`を返し、そうでない場合は`false`を返します。

-----

</details>


<details>
<summary>
<b><code>GetCaptureWindowWidth</code>: 現在キャプチャしているウィンドウの幅を取得</b>
</summary>

<br> 

トリミング前のキャプチャしたウィンドウの幅がピクセル単位で取得されます。

**文法**

C++

```C++
int GetCaptureWindowWidth(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
int GetCaptureWindowWidth(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

現在キャプチャしているウィンドウの幅（ピクセル単位）

ウィンドウをキャプチャしていない場合は初期値である1が返ります。

-----

</details>


<details>
<summary>
<b><code>GetCaptureWindowHeight</code>: 現在キャプチャしているウィンドウの高さを取得</b>
</summary>

<br> 

トリミング前のキャプチャしたウィンドウの高さがピクセル単位で取得されます。

**文法**

C++

```C++
int GetCaptureWindowHeight(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
int GetCaptureWindowHeight(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

現在キャプチャしているウィンドウの高さ（ピクセル単位）

ウィンドウをキャプチャしていない場合は初期値である1が返ります。

-----

</details>


<details>
<summary>
<b><code>GetCaptureFPS</code>: 1秒あたりにキャプチャしたフレーム数を取得</b>
</summary>

<br> 

**文法**

C++

```C++
float GetCaptureFPS(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
float GetCaptureFPS(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

現在の、1秒あたりにキャプチャしているフレーム数

この値は60フレームキャプチャするたびに再計算されます。

-----

</details>


## キャプチャウィンドウのトリミングや表示の制御

<details>
<summary>
<b><code>SwitchReverseCaptureWindow</code>: キャプチャしたウィンドウの左右を反転</b>
</summary>

<br> 

**文法**

C++

```C++
void SwitchReverseCaptureWindow(NM_WindowCapture *windowCaptureObj);
```

C#

```C#
void SwitchReverseCaptureWindow(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

-----

</details>


<details>
<summary>
<b><code>SetLeftMargin</code>: ウィンドウをトリミングする際の左端位置を指定</b>
</summary>

<br> 

**文法**

C++

```C++
void SetLeftMargin(NM_WindowCapture* windowCaptureObj, int margin);
```

C#

```C#
void SetLeftMargin(IntPtr windowCaptureObj, int margin);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `margin`: トリミングする際の左端位置。元ウィンドウの左端から`margin`ピクセルだけ右に移動した位置がトリミング後の左端になります。負の値を指定したときは`margin`が0に設定されます。トリミング後の左端と右端が入れ替わるような状況になる場合は、トリミング後の右端から1ピクセル左の位置に左端が来るように設定されます。

-----

</details>


<details>
<summary>
<b><code>SetRightMargin</code>: ウィンドウをトリミングする際の右端位置を指定</b>
</summary>

<br> 

**文法**

C++

```C++
void SetRightMargin(NM_WindowCapture* windowCaptureObj, int margin);
```

C#

```C#
void SetRightMargin(IntPtr windowCaptureObj, int margin);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `margin`: トリミングする際の右端位置。元ウィンドウの右端から`margin`ピクセルだけ左に移動した位置がトリミング後の右端になります。負の値を指定したときは`margin`が0に設定されます。トリミング後の左端と右端が入れ替わるような状況になる場合は、トリミング後の左端から1ピクセル右の位置に右端が来るように設定されます。

-----

</details>


<details>
<summary>
<b><code>SetTopMargin</code>: ウィンドウをトリミングする際の上端位置を指定</b>
</summary>

<br> 

**文法**

C++

```C++
void SetTopMargin(NM_WindowCapture* windowCaptureObj, int margin);
```

C#

```C#
void SetTopMargin(IntPtr windowCaptureObj, int margin);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `margin`: トリミングする際の上端位置。元ウィンドウの上端から`margin`ピクセルだけ下に移動した位置がトリミング後の上端になります。負の値を指定したときは`margin`が0に設定されます。トリミング後の上端と下端が入れ替わるような状況になる場合は、トリミング後の下端から1ピクセル上の位置に上端が来るように設定されます。

-----

</details>


<details>
<summary>
<b><code>SetBottomMargin</code>: ウィンドウをトリミングする際の下端位置を指定</b>
</summary>

<br> 

**文法**

C++

```C++
void SetBottomMargin(NM_WindowCapture* windowCaptureObj, int margin);
```

C#

```C#
void SetBottomMargin(IntPtr windowCaptureObj, int margin);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `margin`: トリミングする際の下端位置。元ウィンドウの下端から`margin`ピクセルだけ上に移動した位置がトリミング後の下端になります。負の値を指定したときは`margin`が0に設定されます。トリミング後の上端と下端が入れ替わるような状況になる場合は、トリミング後の上端から1ピクセル下の位置に下端が来るように設定されます。

-----

</details>


<details>
<summary>
<b><code>GetLeftMargin</code>: ウィンドウをトリミングする際の左端位置を取得</b>
</summary>

<br> 

**文法**

C++

```C++
int GetLeftMargin(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
int GetLeftMargin(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

ウィンドウをトリミングする際の左端位置

元々のウィンドウの左端を基準に、トリミング後の左端が何ピクセル右にあるかが取得されます。

-----

</details>


<details>
<summary>
<b><code>GetRightMargin</code>: ウィンドウをトリミングする際の右端位置を取得</b>
</summary>

<br> 

**文法**

C++

```C++
int GetRightMargin(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
int GetRightMargin(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

ウィンドウをトリミングする際の右端位置

元々のウィンドウの右端を基準に、トリミング後の右端が何ピクセル左にあるかが取得されます。

-----

</details>


<details>
<summary>
<b><code>GetTopMargin</code>: ウィンドウをトリミングする際の上端位置を取得</b>
</summary>

<br> 

**文法**

C++

```C++
int GetTopMargin(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
int GetTopMargin(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

ウィンドウをトリミングする際の上端位置

元々のウィンドウの上端を基準に、トリミング後の上端が何ピクセル下にあるかが取得されます。

-----

</details>


<details>
<summary>
<b><code>GetBottomMargin</code>: ウィンドウをトリミングする際の下端位置を取得</b>
</summary>

<br> 

**文法**

C++

```C++
int GetBottomMargin(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
int GetBottomMargin(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

**返り値**

ウィンドウをトリミングする際の下端位置

元々のウィンドウの下端を基準に、トリミング後の下端が何ピクセル上にあるかが取得されます。

-----

</details>


<details>
<summary>
<b><code>SetCaptureCursor</code>: マウスカーソルをキャプチャするかを指定</b>
</summary>

<br> 

**文法**

C++

```C++
void SetCaptureCursor(NM_WindowCapture* windowCaptureObj, bool isCaptured);
```

C#

```C#
void SetCaptureCursor(IntPtr windowCaptureObj, bool isCaptured);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `isCaptured`: `true`の場合、マウスカーソルがキャプチャされます。`false`の場合、マウスカーソルはキャプチャされません。

-----

</details>


## 仮想カメラの制御

<details>
<summary>
<b><code>StartVirtualCamera</code>: 仮想カメラや仮想カメラへの映像送信の開始</b>
</summary>

<br> 

仮想カメラへの映像送信を開始します。MediaFoundationの仮想カメラ（NM_WCVCam_MF）が使用可能な場合は、その仮想カメラを起動します。

**文法**

C++

```C++
void StartVirtualCamera(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
void StartVirtualCamera(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

-----

</details>


<details>
<summary>
<b><code>StopVirtualCamera</code>: 仮想カメラや仮想カメラへの映像送信の停止</b>
</summary>

<br> 

仮想カメラへの映像送信を停止します。MediaFoundationの仮想カメラ（NM_WCVCam_MF）が起動している場合は、その仮想カメラを停止します。

**文法**

C++

```C++
void StopVirtualCamera(NM_WindowCapture* windowCaptureObj);
```

C#

```C#
void StopVirtualCamera(IntPtr windowCaptureObj);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

-----

</details>


## プレビュー映像の設定や情報取得

プレビュー映像にはトリミング前のキャプチャされたウィンドウが表示されます。NM_WindowCaputureVirtualCameraではトリミング設定の背景映像に利用しています。

<details>
<summary>
<b><code>SetEnabledCapturePreview</code>: プレビュー映像の有効化 / 無効化</b>
</summary>

<br> 

プレビュー映像を使用しない場合は、この関数で無効化することでプレビュー映像に関する処理をスキップできます。

デフォルトではプレビュー映像が無効となっているので、プレビュー映像を使用する場合は有効に設定してください。

**文法**

C++

```C++
void SetEnabledCapturePreview(NM_WindowCapture* windowCaptureObj, bool enabled);
```

C#

```C#
void SetEnabledCapturePreview(IntPtr windowCaptureObj, bool enabled);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `enabled`: `true`の場合、プレビュー映像が有効になります。`false`の場合、プレビュー映像が無効になります。

-----

</details>


<details>
<summary>
<b><code>CopyCapturePreviewToDXGIResource</code>: D3D11リソースにプレビュー映像を描画（コピー）</b>
</summary>

<br> 

D3D11リソースにプレビュー映像のデータをコピーすることで、映像を描画します。

WPFDXInteropのプラグインを使用している場合、`D3D11Image`クラスのオブジェクトを作成し、そのオブジェクトをWPFの`Image`のソースに設定してください。`D3D11Image`には`OnRender`のイベントがあり、このイベントで渡される`resourcePtr`の引数をこの`CopyCapturePreviewToDXGIResource`に渡すことで、WPFにもプレビュー映像が描画されます。

**文法**

C++

```C++
void CopyCapturePreviewToDXGIResource(NM_WindowCapture* windowCaptureObj, void* resourcePtr);
```

C#

```C#
void CopyCapturePreviewToDXGIResource(IntPtr windowCaptureObj, IntPtr resourcePtr);
```

**引数**

- `windowCaptureObj`: ウィンドウをキャプチャしている`NM_WindowCapture`オブジェクトのポインタ

- `resourcePtr`: プレビュー映像を描画するリソース（`ID3D11Resource`）へのポインタ

-----

</details>


<details>
<summary>
<b><code>GetCapturePreviewWidth</code>: プレビュー映像の幅を取得</b>
</summary>

<br> 

プレビュー映像の幅は、コンパイル時に決まる仮想カメラの映像の幅と同じです。（ソースコードを変更していない場合は1920になります。）

**文法**

C++

```C++
int GetCapturePreviewWidth();
```

C#

```C#
int GetCapturePreviewWidth();
```

**引数**

なし

**返り値**

ピクセル単位のプレビュー映像の幅

-----

</details>


<details>
<summary>
<b><code>GetCapturePreviewHeight</code>: プレビュー映像の高さを取得</b>
</summary>

<br> 

プレビュー映像の高さは、コンパイル時に決まる仮想カメラの映像の高さと同じです。（ソースコードを変更していない場合は1080になります。）

**文法**

C++

```C++
int GetCapturePreviewHeight();
```

C#

```C#
int GetCapturePreviewHeight();
```

**引数**

なし

**返り値**

ピクセル単位のプレビュー映像の高さ

-----

</details>

<br>

[戻る](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/Home)
