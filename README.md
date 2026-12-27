# 마진픽 (MarginPick) — 베타 빌드

도매·오픈마켓 상품 페이지의 가격·배송비 정보를 바탕으로 마진, 부가세, 손익분기 ROAS를 계산하고 후보를 비교·내보내는 Chrome Side Panel 확장 프로그램입니다.

## 설치 방법 (개발자 모드)
1. **Releases** 페이지에서 `margin-pick-1.0.0.zip`을 내려받고 압축을 풉니다.
2. Chrome 주소창에 `chrome://extensions`를 입력하고 우측 상단 **개발자 모드**를 켭니다.
3. **압축해제된 확장 프로그램을 로드합니다**를 클릭해 압축이 풀린 폴더(`margin-pick-1.0.0` 또는 내부 파일이 있는 루트)를 선택합니다.
4. 툴바에서 **마진픽** 아이콘을 눌러 사이드패널을 엽니다.

## 권한 및 저장 방식
- 별도 백엔드 서버나 상시 크롤링을 사용하지 않습니다.
- `activeTab`, `scripting`은 `[현재 페이지 불러오기]` 클릭 시점에만 동작합니다.
- 후보 목록·프리셋·상태는 브라우저 로컬(`chrome.storage.local`)에만 저장됩니다.
- 개인정보처리방침: https://co2nykim-beep.github.io/marginpick-legal/
