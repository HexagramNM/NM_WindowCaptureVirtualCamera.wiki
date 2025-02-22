# トリミング設定用画面の作り方

以下のような、WPFでトリミング後の描画範囲外を半透明の灰色に塗りつぶす表現に少し苦戦しました。実際の対応や知見をまとめます。

![WindowTrimmingInWPF.jpg](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/Assets/WindowTrimmingInWPF.jpg)


## 最終的なxamlコード（OpacityMaskを使用する方法）

詳細のコードは[`NM_WindowCaptureVirtualCamera/MainWindow.xaml`](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/blob/main/NM_WindowCaptureVirtualCamera/MainWindow.xaml)をご覧ください。

```xml
<Viewbox Margin="10,10,170,60" Stretch="Uniform">
    <Canvas x:Name="canvas_windowPreview" Width="640" Height="360">
        <Rectangle x:Name="rectangle_range" Width="100" Height="100" Stroke="Red" StrokeThickness="3" Canvas.Left="270" Canvas.Top="130"/>
        <Rectangle x:Name="rectangle_exclude" Width="640" Height="360" Fill="#7F7F7F7F">
            <Rectangle.OpacityMask>
                <VisualBrush Viewbox="0,0,640,360" Stretch="None" ViewboxUnits="Absolute">
                    <VisualBrush.Visual>
                        <Canvas Width="640" Height="360" >
                            <Rectangle x:Name="rectangle_topMargin" Width="640" Height="130" Fill="Black"/>
                            <Rectangle x:Name="rectangle_bottomMargin" Width="640" Height="130" Canvas.Bottom="0" Fill="Black"/>
                            <Rectangle x:Name="rectangle_leftMargin" Width="270" Height="360" Fill="Black"/>
                            <Rectangle x:Name="rectangle_rightMargin" Width="270" Height="360" Canvas.Right="0" Fill="Black"/>
                        </Canvas>
                    </VisualBrush.Visual>
                </VisualBrush>
            </Rectangle.OpacityMask>
        </Rectangle>
    </Canvas>
</Viewbox>
```

<br>

`rectangle_range`は描画対象の範囲を赤い線で囲む長方形です。その上に`rectangle_exclude`という半透明の灰色で塗りつぶす長方形をキャンバスにかぶさるように配置しています。

このままだと、描画対象の範囲も半透明の灰色で塗られてしまいます。そうならないように`rectangle_exclude`のOpacityMaskに対し、描画対象外の部分を黒で塗りつぶすことで、塗りつぶされたところだけ半透明の灰色が表示されるようにしています。`rectangle_topMargin`, `rectangle_bottomMargin`, `regtangle_leftMargin`, `rectangle_rightMargin`の4つの長方形がこのOpacityMaskの塗りつぶしを行っています。塗りつぶされていない描画対象範囲は半透明の灰色が表示されません。

WPF上でマウスによる操作があった場合、`rectangle_range`のサイズや位置、OpacityMaskを塗りつぶす4つの長方形（`rectangle_topMargin`, `rectangle_bottomMargin`, `regtangle_leftMargin`, `rectangle_rightMargin`）のサイズを変更することで、その時に設定されたトリミング範囲に合うようにしています。OpacityMaskを塗りつぶす4つの長方形については、位置の基準をキャンパスの辺に合わせているので、幅や高さだけ変更すれば良いようになっています。


## 失敗した対応（4枚の灰色半透明長方形を組み合わせる方法）

最初は単純に、描画範囲外のところに4枚の灰色半透明に塗りつぶした長方形を配置することで対応するつもりでした。

しかしこの場合、それらの長方形で重なりがあると、重なった部分だけ色が濃くなってしまいました。また、重なりや抜けが無いように長方形を配置しても、境界のところが灰色半透明に塗りつぶされず、細い線が見えてしまいました。そのため、上記のようにOpacityMaskを用いる方法で対応することになりました。

<br>

[戻る](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/Home)
