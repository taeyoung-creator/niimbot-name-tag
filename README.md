# 🏷️ 이름표 스튜디오 · 님봇 B21

아이들과 함께 귀여운 이름표를 만들어 **NIIMBOT B21**(크림화이트 · 203dpi 흑백 감열식 블루투스 라벨 프린터)로 바로 인쇄하는 웹앱이에요.

- **바로 사용하기**: https://taeyoung-creator.github.io/niimbot-name-tag/
- 파일은 `index.html` 하나예요. (HTML + CSS + JS 단일 파일, 빌드 과정 없음)

## ✨ 기능

- **라벨 크기 프리셋**: 40×20 / 50×30 / 50×50 / 30×15 / 40×30 mm + 직접 입력(mm)
  - 203dpi 기준 픽셀(320×160, 400×240, 400×400, 240×120, 320×240)로 자동 변환, 너비는 8의 배수로 맞춤
- **글자**: 메인 이름(크게, 줄바꿈 가능) + 보조 문구(작게), 글자 크기·굵기·정렬
  - 귀여운 한글 폰트 6종(Google Fonts): Jua · Gaegu · Nanum Pen Script · Hi Melody · Black Han Sans · Gowun Dodum (+ 시스템 고딕)
  - 캔버스에 그리기 전에 `document.fonts.load()` / `document.fonts.ready`로 글꼴을 기다리고 다시 그림
- **테두리 10종**: 없음 · 둥근선 · 점선 · 더블라인 · 리본 · 별 · 하트 · 구름 · 고양이귀 · 왕관
- **흑백 스티커 14종**: 고양이 · 토끼 · 곰돌이 · 공룡 · 별 · 하트 · 꽃 · 무지개 · 자동차 · 딸기 · 크루아상 · 왕관 · 구름 · 아이스크림
  - 위치(없음/왼쪽/오른쪽/위) · 크기 조절, 굵은 선 + 흰 채움으로 감열지에서도 또렷
- **낙서하기**: 미리보기 위에 손가락으로 펜/지우개 그리기(굵기 3단계, 되돌리기, 모두 지우기)
- **실제 인쇄 미리보기**: 1비트 흑백 미리보기 + 진하기(임계값) 슬라이더 + Floyd–Steinberg 디더링 토글
- **보관함**: 즐겨찾기 템플릿을 `localStorage`에 저장 · 불러오기 · 삭제(두 번 눌러 확인). 마지막 작업 상태도 자동 저장
- **님봇 B21 블루투스 인쇄** (`@mmote/niimbluelib` 0.50.0, Web Bluetooth)
  - 연결 · 연결 해제 · 상태 표시(기기명 · 배터리 · 감지된 인쇄 방식 · 인쇄 폭)
  - 인쇄 매수 1~5장, 인쇄 농도 1~5, 인쇄 방식 자동 감지(= B21은 보통 `B21_V1`) 또는 수동 선택(`D11_V1`, `D110`, `B1`, `B21_V1`, `B21_L2B`, `D110M_V4`, `H1S`), 라벨 종류 선택
  - 전송/인쇄 진행률 표시, 인쇄 완료 축하 효과, 오류는 한글로 쉽게 안내
  - 50mm 라벨(400px)처럼 B21 인쇄 폭(48mm = 384px)보다 넓으면 비율을 유지한 채 96%로 줄여 인쇄
- **이미지로 저장 (PNG)**: 지금 미리보기 그대로 순수 흑백 PNG(203dpi 원본의 2배 해상도)로 저장/공유 → 공식 NIIMBOT 앱에서 불러와 인쇄

## 📱 사용 방법 (안드로이드)

1. **안드로이드 크롬**에서 위 GitHub Pages 주소(https)를 엽니다. (웹 블루투스는 HTTPS에서만 동작해요)
2. `꾸미기` 탭에서 라벨지 크기와 이름·폰트·테두리·스티커를 고릅니다. 위쪽 미리보기로 실제 흑백 결과를 바로 확인해요.
3. `인쇄하기` 탭 → **님봇 B21 연결하기** → 크롬에 뜬 기기 목록에서 `NIIMBOT B21`을 고릅니다.
4. 매수·농도를 고르고 **이름표 인쇄하기**를 누릅니다.
5. 블루투스가 연결되지 않으면 **PNG로 저장** → 공식 NIIMBOT 앱의 사진/이미지 가져오기로 인쇄합니다.

> 같은 이름표를 여러 장 뽑을 때는 인쇄 매수(1~5장)를 쓰면 돼요. 같은 라벨을 또 뽑고 싶으면 다시 인쇄하면 됩니다.

## 🔧 `@mmote/niimbluelib` 확인 내역

- 버전: **0.50.0** (2026-12-06 npm 게시, `npm view @mmote/niimbluelib version` = 0.50.0)
- CDN(UMD): `https://unpkg.com/@mmote/niimbluelib@0.50.0/dist/umd/niimbluelib.min.js` (미러: jsDelivr)
  - 전역 이름: `niimbluelib`
- 실제 사용한 API (0.50.0 배포물의 `.d.ts`/구현에서 확인)
  - `new niimbluelib.NiimbotBluetoothClient()` · `client.connect()` → `{ deviceName, result }` · `client.isConnected()` · `client.disconnect()`
  - 이벤트: `connect`, `disconnect`, `heartbeat`, `printpacketprogress`(`progress`), `printprogress`(`page`, `pagesTotal`, `pagePrintProgress`, `pageFeedProgress`)
  - `client.getPrinterInfo()` (`printheadWidth`, `batteryPercents`, `protocolVersion`) · `client.getModelMetadata()` (`model`, `printDirection`, `dpi`) · `client.getPrintTaskType()`
  - `client.protocol.newPrintTask(name, { totalPages, density, labelType, pageColor, statusPollIntervalMs, statusTimeoutMs })`
  - `niimbluelib.ImageEncoder.encodeCanvas(canvas, niimbluelib.PageColorType.SingleColor, printDirection)`
  - 작업 순서: `printInit()` → `printPage(encoded, copies)` → `waitForPageFinished()` → `waitForFinished()` → `printEnd()`
  - 인쇄 방식 이름(`printTaskNames`): `D11_V1`, `D110`, `B1`, `B21_V1`, `B21_L2B`, `D110M_V4`, `H1S` — B21은 `B21_V1`로 자동 감지
  - B21 모델 메타: 203dpi, printDirection `top`, 인쇄 폭 48mm(384 dots), 농도 1~5(기본 3)

## 🔒 개인정보

- 입력한 이름과 저장한 템플릿은 **이 브라우저의 `localStorage`에만** 저장됩니다. 서버로 보내지 않아요.
- 코드와 저장소에는 아이들의 실제 이름·가족 정보 같은 개인정보를 넣지 않았습니다. (기본 예시: `김별이`, `해님반`)
- 프린터 제어는 사용자의 브라우저와 B21 사이의 블루투스 연결로만 이뤄집니다.

## ⚠️ 참고

- 이 페이지는 개인용 도구이며 NIIMBOT과 관련이 없습니다. NIIMBOT · 님봇은 NIIMBOT의 상표입니다.
- 웹 블루투스는 안드로이드 크롬(HTTPS)에서만 동작합니다. 아이폰 사파리 등에서는 **PNG로 저장**을 이용해 주세요.
- 프린터를 공식 NIIMBOT 앱과 동시에 연결하면 연결이 끊길 수 있습니다.
- [niimbluelib](https://github.com/MultiMote/niimbluelib)은 MIT 라이선스로 공개된 비공식 오픈소스 라이브러리입니다.
