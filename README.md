# L20260903

SDL2 창을 열고 입력·월드·렌더러 구조를 다루는 C++ 게임 엔진 수업 실습입니다.

## Visual Studio에서 실행

1. Windows에서 Visual Studio와 **C++를 사용한 데스크톱 개발** 워크로드, Windows SDK를 설치합니다.
2. [`L20260902.sln`](./L20260902.sln)을 엽니다. 솔루션 이름은 이전 실습 이름인 L20260902를 사용합니다. SDL2 헤더 및 SDL2와 SDL2main 라이브러리를 프로젝트가 찾을 수 있어야 합니다. 실행 폴더에도 빌드 아키텍처와 맞는 SDL2 런타임이 필요합니다.
3. `Ctrl+Shift+B`로 빌드합니다. 빌드가 끝나면 `Ctrl+F5`로 실행하거나 `F5`로 디버거를 붙입니다.

## 처음 볼 파일

| 파일 | 역할 |
| --- | --- |
| [`main.cpp`](./main.cpp) | 프로그램 진입점과 실습 코드 |
| [`Engine.cpp`](./Engine.cpp) | 엔진 초기화와 실행 루프 |
| [`World.cpp`](./World.cpp) | 월드 구현 |
| [`Renderer.cpp`](./Renderer.cpp) | 렌더러 구현 |

## 무엇을 확인할 수 있나요?

현재 실행 진입점은 `SDL_main`입니다. 정상적으로 시작되면 제목이 `Game`인 800×600 SDL 창이 열립니다. 엔진 반복 구조는 `Engine.cpp`에서 확인하세요.
