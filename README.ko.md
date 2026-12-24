# entd-logo

국민대학교 영상디자인학과(ENTD) 아이덴티티 로고 생성 프로그램입니다. Processing과 GLSL 셰이더로 만들었습니다. 파라미터를 자유롭게 조절해서 새로운 로고를 만들고 기록해보세요.

상태: 2018년에 완성했고, 기록용으로 둡니다.

[English](README.md)

## 실행

1. [Processing](https://processing.org/download)을 설치합니다.
2. Processing의 라이브러리 관리자에서 ControlP5를 설치합니다.
3. `ENTD_LOGO/ENTD_LOGO.pde`를 열고 실행합니다.

## 조작

| 항목 | 범위 | 시작값 | 하는 일 |
|---|---|---|---|
| `speed` | 0.01~0.05 | 0.01 | 로고 내부를 이루는 색의 변화 속도 |
| `setRectSize` | 0~499 | 200 | 로고의 크기. 꼭짓점이 중심에서 얼마나 멀리 퍼질지 정합니다 |
| `setInterval` | 10~500 | 100 | 생성된 로고가 보이는 시간(프레임 수) |
| `returnRate` | 0.01~1.0 | 0.1 | 로고의 변화 속도 |
| `backgroundR`, `backgroundG`, `backgroundB` | 0~255 | 0 | 배경의 RGB 값 |
| `textColorToggle` | 켬 / 끔 | 켬 | ENTD 글자의 색. 켜면 흰색, 끄면 검은색 |
| `setTextSize` | 0~50 | 15 | 글자의 크기 |
| `record` | 켬 / 끔 | 끔 | 켜져 있는 동안 화면을 바탕화면의 `result0` 폴더에 PNG 시퀀스로 기록합니다. 다음 기록은 `result1`에 들어갑니다 |

번호는 프로그램을 다시 켤 때마다 0부터 시작하니, 다시 기록하기 전에 이전 폴더를 옮겨 두세요.

## 라이선스

코드는 [MIT License](LICENSE)입니다. `ENTD_LOGO/data/frag.glsl`의 노이즈 함수는 Ian McEwan(Ashima Arts)의 코드이고 역시 MIT입니다([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). 이 라이선스는 코드에만 적용되며, 학과 이름과 로고의 사용 권리는 포함하지 않습니다.
