# DeskNoise

Windows 트레이 상주형 음원 생성기입니다. 톤과 잡음을 최대 세 겹까지 동시에
재생해서, 배경으로 깔아 둘 소리를 직접 만들 수 있습니다.

English: [README.md](README.md)

## 기능

- **음원 다섯 가지** — 삐 소리(사인파), 바람 소리(좁은 대역 노이즈), 라디오
  잡음(화이트 노이즈), 빗소리(핑크 노이즈), 파도 소리(브라운 노이즈)
- **소리 레이어 세 개**가 함께 재생됩니다. 레이어마다 음원, 주파수, 대역폭,
  음량, 좌우를 따로 조정합니다
- **모든 잡음에 대역 필터**가 걸립니다. 대역폭을 좁히면 지정한 주파수 주변만
  남고, 전체로 열면 원래의 넓은 잡음 그대로입니다
- **흔들림** — 순음에서 아주 가까운 두 주파수를 겹쳐 음량이 물결치게 합니다.
  단조로운 톤이 덜 지루해집니다
- **재생 주기** — 계속 재생하거나, 정해진 시간만큼 재생하고 간격을 두는 것을
  반복할 수 있습니다. 재생이 끝날 때 음량을 서서히 줄이도록 설정할 수도 있습니다
- **프리셋** 저장
- **트레이 상주** — 창을 닫아도 트레이에 남아 계속 재생합니다
- **한국어와 영어**, Windows 표시 언어를 따라갑니다

## 단축키

`Ctrl+Alt+M`은 창이 없어도 동작합니다. 나머지는 창이 활성 상태일 때 사용합니다.

| 키 | 동작 |
| --- | --- |
| `Space` | 재생과 정지 |
| `+`, `-` | 전체 음량을 5%씩 조정 |
| `Ctrl+Alt+M` | 다른 프로그램을 쓰는 중에도 재생과 정지 |

## 요구 사항

Windows 10 이상. 별도로 설치할 런타임이 없습니다. 정적 CRT로 연결한 단일
실행 파일입니다.

## 빌드

Visual Studio 2022의 C++ 데스크톱 워크로드가 필요합니다. `cl.exe`를 직접
호출하므로 프로젝트 파일이나 CMake는 없습니다.

```
build.bat         릴리즈, build\DeskNoise.exe 생성
build.bat debug   디버그, build\DeskNoise-debug.exe 생성
```

Visual Studio 설치 경로가 기본값과 다르면 `build.bat` 위쪽의 `VS` 경로를
변경하십시오.

## 설정 파일

설정과 프리셋은 `%APPDATA%\DeskNoise\config.ini`에 저장됩니다.

## 명령줄 옵션

| 옵션 | 동작 |
| --- | --- |
| `/tray` | 창 없이 트레이에서 시작합니다. |
| `/lang=ko`, `/lang=en` | Windows 설정 대신 지정한 언어를 사용합니다. |

## 소스 구성

| 파일 | 내용 |
| --- | --- |
| `src/main.cpp` | 창, 레이아웃, 레이어 편집, 프리셋, 트레이 아이콘, 설정 |
| `src/audio.h`, `src/audio.cpp` | WASAPI 공유 모드 출력과 음원 생성 |
| `src/i18n.h`, `src/i18n.cpp` | 모든 UI 문자열, 한국어와 영어를 나란히 관리 |
| `src/app.rc`, `src/resource.h` | 아이콘, 매니페스트, 버전 정보, 프리셋 이름 대화상자 |

## 같은 개발자의 다른 도구

- [TabStick](https://tabstick.com/), 창에 붙는 인덱스 메모.
- [Edgetree](https://edgetree.vercel.app/), 화면 가장자리에 고정되는 VS Code
  탐색기 방식의 파일 탐색 유틸리티.
- [SweepCap](https://sweepcap.vercel.app/), 드래그가 곧 캡처가 되는 캡처
  유틸리티.
- [MagicLoupe](https://magicloupe.vercel.app/), 화면을 실시간으로 확대하고 요소의
  간격과 크기 측정, 픽셀 색 추출을 할 수 있는 확대 유틸리티.

## 라이선스

라이선스는 MIT입니다. [LICENSE](LICENSE)를 참고하십시오.

DeskNoise는 Windows SDK만 사용하며 포함된 외부 코드가 없습니다. 널리 알려진
알고리즘 두 가지를 발표된 그대로 사용합니다. 핑크 노이즈 필터는 musicdsp.org에
공개된 Paul Kellett의 방식이고, 대역 통과 필터 계수는 Robert Bristow-Johnson의
Audio EQ Cookbook을 따릅니다. 둘 다 저자가 공개 도메인으로 배포한 것입니다.
