# VFW를 이용한 MFC
>
### 1. Visual Studio 2017 열기
>***
>
>
>
> <img src="https://raw.githubusercontent.com/tony9402/ComputerVision/master/Pictures/Making%20MFC.JPEG?token=Ac0_RDHPo5pbRZV6oEbQHHoWJIBIT8kKks5Zj7-SwA%3D%3D" width="640" height="480">>
>
>
>
>
>
>**MFC 응용 프로그램**을 누르고 이름을 **ImageProcessBase**쓰고 확인을 누르자. (솔루션용 디렉터리 만들기는 꼭 할 필요는 없다.)
>***
>
>
><img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Making%20MFC2.JPEG?raw=true" width="640" height="480">
>
>**대화 상자 기반**으로 선택하고 **SDL**(Security Development Lifecycle)을 해제해주자
>***
>
>
### 2. 웹캠 연결 소스
> OpenCV대신 VFW(Video for windows)를 이용하기 위해 Visual Studio MFC에서 몇가지 소스를 추가해야한다.
> 
> 1. **ImageProcessBaseDlg.h**에 vfw 라이브러리 추가
> ~~~~
> #pragma comment(lib,"vfw32,lib")
>
> #include"vfw.h"
> #include"afxwin.h"
>
> #define _DEF_WEBCAM 1000
>
> LRESULT CALLBACK CallbackOnFrame(HWND hWnd, LPVIDEOHDR lpVHdr);
> ~~~~
>
> **ImageProcessBaseDlg.h**맨 위(#pragma once 밑)에다가 윗 소스를 추가하고
>
>~~~~
>    void OnDestroy();
>
> public:
>    afx_msg void OnBnClickedOk();
>
>    HWND m_Cap;
>    CStatic m_stDisplay;
> ~~~~
>
> *class CImageProcessBaseDlg : public CDialogEx* 안 마지막에 윗 소스를 추가해주면 된다.
>
> (아래 그림 참고)
> <img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Add%20Source.JPEG?raw=true" width="720" height="640">
>
> 2. **ImageProcessBaseDlg.cpp** 웹캠 연결 소스 추가
> ~~~~
>RECT m_Rect = { 0, 0, 640, 480 };     // 생성하고 싶은 사이즈를 RECT 변수에 초기화. 
>                                      //  여기서는 1024x768로 설정하였다.
>    AdjustWindowRect(&m_Rect, WS_OVERLAPPEDWINDOW, FALSE);
>    int width = m_Rect.right - m_Rect.left;
>    int height = m_Rect.bottom - m_Rect.top;
>    this->SetWindowPos(NULL, 0, 0, width, height, SWP_NOSIZE);
> 
>    // 윈도우 생성
>    m_Cap = capCreateCaptureWindow(TEXT("Image Test"), WS_CHILD 
>                                     | WS_VISIBLE, 0, 0, 640, 480, this->m_hWnd, NULL);
> 
>    // 콜백함수 지정
>    if (capSetCallbackOnFrame(m_Cap, CallbackOnFrame) == FALSE) {
>        return FALSE;
>    }
> 
>    // 카메라 드라이버와 연결
>    if (capDriverConnect(m_Cap, 0) == FALSE) {
>        return FALSE;
>    }
> 
>    capPreviewRate(m_Cap, 33);    // 초당 프레임 지정
>    capOverlay(m_Cap, false);
>    capPreview(m_Cap, true);        // 미리보기 기능 설정
> 
>    if (BmInfo.bmiHeader.biBitCount != 24) {
> 
>        BmInfo.bmiHeader.biBitCount = 24;
>        BmInfo.bmiHeader.biCompression = 0;
>        BmInfo.bmiHeader.biSizeImage = BmInfo.bmiHeader.biWidth * 
>                                       BmInfo.bmiHeader.biHeight * 3;
> 
>        capGetVideoFormat(m_Cap, &BmInfo, sizeof(BITMAPINFO));
>    }
> ~~~~
> *BOOL CImageProcessDlg::OnInitDialog()* 안에 TODO 주석처리 된 부분 밑에 윗 소스를 추가하면 된다.
> 
> ~~~~
> BITMAPINFO BmInfo;
> LPBYTE pImgBuffer;
> ~~~~
> 윗 소스는 vfw 라이브러리의 웹캠 연결을 위한 코드이다.
> 
> bmInfo 변수는 거의 윗쪽에 전역변수로 선언해 두면 된다.
> 
> 
> ~~~~
> void CImageProcessBaseDlg::OnDestroy()
> {
>    CDialog::OnDestroy();
> 
>    capDriverDisconnect(m_Cap);
> 
>    if (pImgBuffer != NULL) {
>        delete[] pImgBuffer;
>    }
>}
> 
>LRESULT CALLBACK CallbackOnFrame(HWND hWnd, LPVIDEOHDR lpVHdr)
>{
>    /* 
>    영상 데이터는 
>    lpVHdr->lpData 에 1차원 배열로 저장되어 있다.
>
>    여기에 영상처리 코드를 넣으면 된다.
>    
>    */
> 
>    return (LRESULT)true;
>}
>~~~~
> 윗 소는 OnDestroy 함수와 콜백함수이다. 이 소스는 맨 밑에 넣으면 된다.(아래 그림 참고)
> ***
> <img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Add%20Source2.JPEG?raw=true" width="640" height="480">
>
> ***
>
> <img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Add%20Source%203.JPEG?raw=true" width="300" height="240">
>
> ***
>
> <img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Add%20Source%204.JPEG?raw=true" width="640" height="480">
>
> ***


출처 : [tistory.com](http://ksj14.tistory.com/entry/MFC-Dialog-based-MFC-%EA%B8%B0%EB%B3%B8-%EC%98%81%EC%83%81%EC%B2%98%EB%A6%AC-window-%EB%A7%8C%EB%93%A4%EA%B8%B0)
