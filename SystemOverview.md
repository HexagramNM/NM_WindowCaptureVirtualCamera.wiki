# システムの概要

## 構成

NM_WindowCaptureVirtualCameraは以下の4つから構成されており、図のようにつながっています。

- NM_WindowCaptureVirtualCamera（WPFアプリケーション）
- NM_WindowCapture（ウィンドウキャプチャやトリミングを行うDLL）
- NM_WCVCam_DS（DirectShowを使用した仮想カメラ）
- NM_WCVCam_MF（MediaFoundationを使用した仮想カメラ）

![SystemFlow.jpg](Assets/SystemFlow.jpg)

## 役割

それぞれのアプリケーションやDLLは以下の通りです。

- **NM_WindowCaptureVirtualCamera**
    - メインのGUI
    - NM_WindowCaptureをロードし、GUIでの操作をもとにNM_WindowCaptureを制御する
        - ウィンドウのピッカーの開始
        - キャプチャされるウィンドウのプレビュー表示
        - トリミングのパラメタの設定
        - マウスカーソルをキャプチャするかの設定
        - 仮想カメラの開始、終了操作
        - 仮想カメラに送る共有テクスチャの操作（共有状態や左右反転）

- **NM_WindowCapture**
    - WinRTのWindowsGraphicsCapture APIを使用したウィンドウピッカー処理、ウィンドウキャプチャ処理
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/WinRT_WindowsGraphicsCapture)
        - 関連Qiita記事：[WinRTのWindowsGraphicsCaptureAPIでキャプチャしたウィンドウをDirectShowで自作した仮想カメラに映そう](https://qiita.com/HexagramNM/items/8493350d40608433421c)
    - キャプチャされたウィンドウの位置調整、トリミング処理（DirectXで共有テクスチャにオフスクリーンレンダリングしています。）
        - [オフスクリーンレンダリングの解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/OffscreenRendering)
        - 関連Qiita記事：[DirectXとMediaFoundation仮想カメラとの効率の良い連携](https://qiita.com/HexagramNM/items/66895f843d12e4ebd203)
    - DirectXの共有テクスチャとして、キャプチャされたウィンドウを仮想カメラに共有
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/SharedTexture)
        - 関連Qiita記事：[DirectXでテクスチャを別プロセスに共有する](https://qiita.com/HexagramNM/items/5fa74f59f0b7bb4b80e9)
    - NM_WCVCam_MFの開始、終了
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/StartMFVCam)

- **NM_WCVCam_DS**
    - NM_WindowCaptureから共有されたDirectXの共有テクスチャを取得
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/GetDXDeviceWithSharedTexture)
        - 関連Qiita記事：[共有テクスチャ取得用として適切なDirectXデバイスを検索する](https://qiita.com/HexagramNM/items/7d70f12dd1f04a32abb3)
    - DirectShowの仮想カメラの仕組みで共有テクスチャにあるキャプチャウィンドウを映像のサンプルとして送信
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/DirectShowVirtualCamera)
        - 関連Qiita記事：[DirectShowで仮想カメラを自作しよう](https://qiita.com/HexagramNM/items/2311f025f3af758c83a0)
    - 共有テクスチャから映像サンプルを取り出す際に、Compute Shaderで効率よくデータを取り出す
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/SamplingWithComputeShader)
        - 関連Qiita記事：[ComputeShaderでの最適化例: DirectShowの仮想カメラ](https://qiita.com/HexagramNM/items/b75ca3894b88bdaf1c0b)

- **NM_WCVCam_MF**
    - NM_WindowCaptureから共有されたDirectXの共有テクスチャを取得
    - MediaFoundationの仮想カメラの仕組みで共有テクスチャにあるキャプチャウィンドウを映像のサンプルとして送信
        - [解説](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/MediaFoundationVirtualCamera)
        - 関連Qiita記事：[MediaFoundationの仮想カメラで、キャプチャしたウィンドウを映してみた](https://qiita.com/HexagramNM/items/52f5442f26dce89d3502)

## 昔に書いたQiita記事の内容からの変更点

- **DirectShowのインクルードファイルのリポジトリ**

    こちらの記事では、DirectShow開発に必要なインクルードファイルなど含むソースコードを、ミラーリングされたリポジトリから取得しておりました。

    [DirectShowで仮想カメラを自作しよう](https://qiita.com/HexagramNM/items/2311f025f3af758c83a0#%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E3%81%AB%E5%BF%85%E8%A6%81%E3%81%AA%E3%82%A4%E3%83%B3%E3%82%AF%E3%83%AB%E3%83%BC%E3%83%89%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%8C%E8%A6%8B%E3%81%A4%E3%81%8B%E3%82%89%E3%81%AA%E3%81%84)

    この記事のコメントで教えていただきましたが、Microsoftさんが公式でそれらのファイルのリポジトリを出していたので、そのリポジトリにあるファイルを使用するように変更しました。

    [microsoft/Windows-classic-samples](https://github.com/microsoft/Windows-classic-samples)


- **ウィンドウキャプチャと仮想カメラの分離**

    こちらの記事では、仮想カメラのコードとウィンドウキャプチャのコードをひとまとめにしており、DirectShowの仮想カメラからキャプチャ処理を呼び出していました。

    [WinRTのWindowsGraphicsCaptureAPIでキャプチャしたウィンドウをDirectShowで自作した仮想カメラに映そう](https://qiita.com/HexagramNM/items/8493350d40608433421c)

    しかし以下の点から、ウィンドウキャプチャのコードと仮想カメラのコードは分離したほうが良いと判断しております。

    - MediaFoundationの仮想カメラの処理はセッション0上で呼び出され、そもそもユーザのデスクトップ上にあるウィンドウハンドルを取得したり、ウィンドウをキャプチャすることができない

    - DirectShowとWinRTのコードを併用しようとすると、ライブラリが競合してしまい、解決するのにひと手間かける必要がある

        - 参考：[コンパイル時の注意点](https://qiita.com/HexagramNM/items/8493350d40608433421c#%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E6%99%82%E3%81%AE%E6%B3%A8%E6%84%8F%E7%82%B9)

    この分離により、結果としてピッカーの起動処理も仮想カメラから分離されることになりました。また、元々の記事ではピッカーを開く時に新たにウィンドウを作り、ピッカーと紐づけておりました。しかし、今回のNM_WindowCaptureVirtualCameraにはGUIウィンドウがあるため、新たにウィンドウを作ることはせず、このGUIウィンドウをピッカーに紐づけております。

    分離とは関係ない修正ですが、元々の記事では`GraphicsCapturePicker.PickSingleItem`からの返り値を受け取り、タスクの状態確認や選択されたウィンドウの取得を仮想カメラ側のメインループ（`FillBuffer`メソッド）で独自に行っていました。今回、選択されたウィンドウを`co_await`で受け取るようにし、独自実装していた処理は除去しました。（当時も適切に排他処理すれば、`co_await`で対応できたように思います。）`co_await`が使用できるように、Visual Studioのプロジェクト側で`/await`のオプションを追加しております。


- **オフスクリーンレンダリングと仮想カメラの分離**

    こちらの記事では、位置調整やトリミングのためのオフスクリーンレンダリングをMediaFoundationの仮想カメラから行っていました。

    [DirectXとMediaFoundation仮想カメラとの効率の良い連携](https://qiita.com/HexagramNM/items/66895f843d12e4ebd203)

    しかし、以下の理由からオフスクリーンレンダリングの処理と仮想カメラは分離し、オフスクリーンレンダリング後の画像を共有テクスチャとして渡したほうが良いと判断しております。
    （オフスクリーンレンダリング処理はNM_WindowCaptureにウィンドウキャプチャ処理とまとめています。）

    - オフスクリーンレンダリングの処理をそれぞれの仮想カメラに重複して書く必要がなくなる。

    - オフスクリーンレンダリング後の画像だけ共有テクスチャで送ればよくなり、トリミング情報など仮想カメラに送る必要のあるものが減る。

        - 仮想カメラ側でオフスクリーンレンダリングしてしまうと、映像の左右反転やトリミングなどの情報を仮想カメラに送る手段が別に必要になる。

    - キャプチャできるウィンドウサイズの制限がなくなる。
    
        - キャプチャされるウィンドウはDirectXのテクスチャとして取得できるが、大きさが変わりうる。

        - 仮想カメラでオフスクリーンレンダリングする場合は、大きさ変更に対応するため、あらかじめ大きなテクスチャを作成し、そこにキャプチャされたウィンドウをコピーしていた。
        しかし、この場合はキャプチャできるウィンドウの上限があらかじめ作成する大きなテクスチャのサイズに制限されてしまう。

        - ウィンドウキャプチャのタイミングでオフスクリーンレンダリングする場合は、取得されたテクスチャをそのままオフスクリーンレンダリングで使用すればよく、
        あらかじめ大きなテクスチャを作成する必要はなくなった。結果として、キャプチャできるウィンドウサイズの制限を回避できるようになった。

<br>

[戻る](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/Home)
