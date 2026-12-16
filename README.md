# Mezza Desktop

[Windows 설치 파일](https://github.com/zias7039/Mezza-Releases/releases/latest/download/Mezza_Setup.exe) · [버전별 변경 사항](https://github.com/zias7039/Mezza-Releases/releases)

설치 파일은 공개되어 있으며 앱 실행에는 PC별 라이선스가 필요합니다. 기존 사용자는 시작 메뉴의 Mezza 설정에서 업데이트를 확인하세요.

DART 공시에서 **운용사별 조회**를 열고 운용사를 선택하면 해당 운용사 자료만 내려받습니다. **일정 일괄 등록**은 확인한 일정만 원장에 추가합니다. 최신 공시 확인과 원장 등록에는 본인 OpenDART 인증키가 필요합니다.

## 공시 자료

출처는 [금융감독원 OpenDART](https://opendart.fss.or.kr/)의 전환사채·신주인수권부사채·교환사채 발행결정 공시입니다. Mezza가 공시에서 추출·가공한 자료로 금융감독원의 심사·승인을 받은 서비스가 아닙니다. 접수번호로 [DART](https://dart.fss.or.kr/) 원문을 확인하세요.

운용사명이 식별된 배정 내역만 포함합니다. 발행결정상의 배정은 실제 납입이나 현재 보유를 의미하지 않습니다. 정정·철회, 원문 형식 차이로 누락이 있을 수 있습니다. 계산한 일정은 계약서와 대조하세요.

[v1/index.json](v1/index.json)에 기준일과 운용사별 파일의 SHA-256이 있습니다. 각 파일은 zlib으로 압축한 JSON입니다. 자료는 공개되며, 앱은 목록의 전자서명과 요청한 파일의 해시를 검증합니다.
