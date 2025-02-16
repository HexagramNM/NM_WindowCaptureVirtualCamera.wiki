# MediaFoundationの仮想カメラ起動

MediaFoundationの仮想カメラを作成する場合は、Windows11から追加された`MFCreateVirtualCamera`関数を呼び出します。これを普通に`mfvirtualcamera.h`をインクルードして呼び出してしまうと、Windows11でしか動かないものとなってしまい、NM_WindowCapture.dllを読み込んだプログラムがWindows10上では起動したタイミングでエラーで落ちてしまいます。

Windows10でも使用できるdllにするためには、必要なdll（`mfsensorgroup.dll`）を動的ロードするように実装する必要があります。こうすることで、Windows10ではただMediaFoundationの仮想カメラが使用できないだけで、dllやそれを読み込むプログラムは動作するものとなります。

```C++
typedef HRESULT(WINAPI* PFN_MFCreateVirtualCamera)(MFVirtualCameraType,
    MFVirtualCameraLifetime, MFVirtualCameraAccess, LPCWSTR, LPCWSTR, 
    const GUID*, ULONG, IMFVirtualCamera**);

void NM_WindowCapture::CreateVirtualCamera()
{
    if (_vcam != nullptr) 
    {
        return;
    }

    HMODULE hMFSensorGroup = LoadLibraryW(L"mfsensorgroup.dll");
    if (!hMFSensorGroup)
    {
        return;
    }

    PFN_MFCreateVirtualCamera pMFCreateVirtualCamera = 
        reinterpret_cast<PFN_MFCreateVirtualCamera>(GetProcAddress(hMFSensorGroup, "MFCreateVirtualCamera"));
    if (pMFCreateVirtualCamera)
    {
        HRESULT hr = pMFCreateVirtualCamera(MFVirtualCameraType_SoftwareCameraSource,
            MFVirtualCameraLifetime_Session,
            MFVirtualCameraAccess_CurrentUser,
            NAME_NM_WCVCam_MF,
            CLSID_TEXT_NM_WCVCam_MF,
            nullptr, 0, _vcam.put());

        if (hr == S_OK)
        {
            _vcam->Start(nullptr);
        }
    }

    FreeLibrary(hMFSensorGroup);
}
```


<br>

[戻る](https://github.com/HexagramNM/NM_WindowCaptureVirtualCamera/wiki/Home)
