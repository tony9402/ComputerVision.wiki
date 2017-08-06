# VFW를 이용한 MFC

> ### 1. Visual Studio 2017 열기
***



<img src="https://raw.githubusercontent.com/tony9402/ComputerVision/master/Pictures/Making%20MFC.JPEG?token=Ac0_RDHPo5pbRZV6oEbQHHoWJIBIT8kKks5Zj7-SwA%3D%3D" width="640" height="480">





**MFC 응용 프로그램**을 누르고 이름을 **ImageProcessBase**쓰고 확인을 누르자. (솔루션용 디렉터리 만들기는 꼭 할 필요는 없다.)
***


<img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Making%20MFC2.JPEG?raw=true" width="640" height="480">

**대화 상자 기반**으로 선택하고 **SDL(Security Development Lifecycle)**을 해제해주자
***


> ### 2. 웹캠 연결 소스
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
> <img src="https://github.com/tony9402/ComputerVision/blob/master/Pictures/Add%20Source.JPEG?raw=true" width="640 height="480">