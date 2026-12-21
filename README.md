<h1 align="center">Mezza Desktop</h1>

<p align="center">메자닌(CB·BW·EB)의 풋·콜·리픽싱·만기 일정을 DART 공시에서 읽어 와 내 원장으로 관리하는 Windows 앱입니다.</p>

<p align="center">
<a href="https://github.com/zias7039/Mezza-Releases/releases/latest/download/Mezza_Setup.exe"><b>설치 파일 받기 (Mezza_Setup.exe)</b></a>
&nbsp;·&nbsp;
<a href="https://zias7039.github.io/Mezza-Releases/"><b>사용 설명서</b></a>
&nbsp;·&nbsp;
<a href="https://github.com/zias7039/Mezza-Releases/releases">버전별 변경 사항</a>
</p>

<p align="center"><img src="docs/screens/ledger.png" width="880" alt="Mezza 일정 관리 화면. 가상 예시 종목의 조기 상환, 풋옵션 청구, 리픽싱, 만기 상환 일정이 남은 기간, 금액, 담당자와 함께 날짜순으로 나열되어 있다."></p>
<p align="center"><sub>일정 관리 · 남은 기간과 일정 유형을 날짜순으로 봅니다. 화면의 종목·펀드·담당자는 가상 예시입니다.</sub></p>

<table>
<tr>
<td width="33%" valign="top"><img src="docs/screens/dart-list.png" alt="DART 발행 공시 목록. 최근 30일 CB 발행결정마다 발행 총액, 납입일, 만기일과 풋·콜 일정 개수가 표시되어 있다."><br><b>공시 조회</b><br><sub>최근 5년 CB·BW·EB 발행결정을 모아 풋·콜 일정 개수까지 보여 줍니다.</sub></td>
<td width="33%" valign="top"><img src="docs/screens/dart-detail.png" alt="성일하이텍 4CB 공시 상세. 원문에서 읽은 풋옵션 청구 16건, 계산값 표시가 붙은 리픽싱 8건, 콜 통지 표 분류 안내가 보인다."><br><b>공시 상세</b><br><sub>원문에서 읽은 날짜와 계산값을 나눠 보여 주고, 고른 일정만 원장에 등록합니다.</sub></td>
<td width="33%" valign="top"><img src="docs/screens/calendar.png" alt="2026년 12월 캘린더. 가상 예시 일정이 유형별 색 점과 함께 날짜 칸에 표시되어 있다."><br><b>캘린더</b><br><sub>풋·콜·리픽싱·상환을 색으로 나눠 한 달 단위로 봅니다.</sub></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><b>어떻게 읽나요?</b><br>표에 적힌 날짜는 그대로 쓰고, 문장으로만 적힌 날짜는 계산값으로 따로 표시합니다.<br><a href="#일정-추출-방식">일정 추출 방식 보기</a></td>
<td width="50%" valign="top"><b>무엇이 필요한가요?</b><br>Windows와 OpenDART 인증키가 필요합니다. 원장은 내 PC에만 저장됩니다.<br><a href="#설치와-업데이트">설치와 업데이트 보기</a></td>
</tr>
</table>

운용사별 대시보드와 매일 아침 일정 메일(처음엔 꺼짐)도 쓸 수 있습니다.

## 일정은 이렇게 생깁니다

예시: 성일하이텍 4CB 원문 표에서 읽은 일정(일부). 막대는 청구·통지 기간, 마름모는 계산한 리픽싱일입니다.

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %y.%m
    todayMarker off
    section 풋 청구
    1차 지급 10-27 :p1, 2026-08-28, 2026-09-28
    2차 지급 01-27 :p2, 2026-11-28, 2026-12-28
    3차 지급 04-27 :p3, 2027-02-26, 2027-03-29
    section 콜 통지
    10-27 매매 :c1, 2026-10-07, 2026-10-19
    11-27 매매 :c2, 2026-11-07, 2026-11-17
    12-27 매매 :c3, 2026-12-07, 2026-12-17
    01-27 매매 :c4, 2027-01-07, 2027-01-18
    02-27 매매 :c5, 2027-02-07, 2027-02-17
    03-27 매매 :c6, 2027-03-07, 2027-03-17
    04-27 매매 :c7, 2027-04-07, 2027-04-19
    section 전환
    전환 청구 시작 :milestone, 2026-10-27, 0d
    리픽싱 12-28 :milestone, 2026-12-28, 0d
```

## 일정 추출 방식

원문 표에 적힌 날짜는 그대로 쓰고(초록), 문장으로만 적힌 일정은 계산해 계산값으로 표시합니다(노랑). 근거가 모호하면 일정을 만들지 않습니다(빨강).

```mermaid
flowchart TD
    A["OpenDART<br/>공시 목록"] --> B{{"CB·BW·EB<br/>발행결정인가?"}}
    B -- 아니오 --> X["사용 안 함"]
    B -- 예 --> C{{"철회·후속 정정<br/>회차 없음?"}}
    C -- 예 --> R["원문 확인 필요"]
    C -- 아니오 --> D["원문 XML 정리<br/>인코딩·표 제목<br/>수리"]
    D --> E["서식 칸<br/>납입·만기<br/>청구 기간<br/>전환가"]
    D --> F["풋·콜 표<br/>청구 시작·마감<br/>지급일"]
    D --> G1["콜 조항 문장<br/>매월·매 N개월<br/>매매일"]
    D --> G2["전환가 조정<br/>매 N개월<br/>리픽싱일"]
    G2 --> G3["주말·공휴일이면<br/>다음 영업일"]
    E --> H{{"같은 날짜에<br/>조건 충돌?"}}
    F --> H
    G1 --> H
    G3 --> H
    H -- 예 --> R
    H -- 아니오 --> I["일정 후보"]
    I --> J["등록 직전<br/>최종 보고서<br/>재확인"]
    J --> K[("내 원장")]
    classDef raw fill:#e6f4ea,stroke:#1e8e3e,color:#0d3b1e
    classDef calc fill:#fef7e0,stroke:#b06000,color:#3d2400
    classDef stop fill:#fce8e6,stroke:#c5221f,color:#5c0b09
    class E,F raw
    class G1,G2,G3 calc
    class R stop
```

### 풋·콜 표를 일정으로 인정하는 기준

```mermaid
flowchart TD
    T["공시 속 표"] --> P{{"정정 전 표?"}}
    P -- 예 --> S["건너뜀"]
    P -- 아니오 --> Q{{"머리글에<br/>상환·청구 단어<br/>From·To<br/>지급일 열?"}}
    Q -- 없음 --> S
    Q -- 있음 --> W{{"콜 조항 바로 뒤<br/>N일 전~M일 전<br/>= 콜 통지 기간?"}}
    W -- 예 --> CALL["콜 통지 일정<br/>제목이 풋이어도"]
    W -- 아니오 --> KIND["머리글 단어로<br/>풋 또는 콜"]
    CALL --> ROW{{"행마다 날짜 3개<br/>시작≤마감≤지급<br/>납입~만기 안?"}}
    KIND --> ROW
    ROW -- 예 --> OK["일정 1건<br/>날짜 = 마감일"]
    ROW -- 아니오 --> S
```

### 조건 값과 잔액

| 항목 | 읽는 방법 |
|---|---|
| YTP·YTC·콜 한도 | 원문 문장에서 값이 하나로만 나올 때 씁니다. 서로 다른 값이 나오면 "추출 실패" |
| YTP 역산 | 표면이자 0%이고 풋 상환율이 하나의 복리 이율로 모두 맞을 때만 |
| 리픽싱 | "발행일로부터 매 N개월"처럼 주기가 하나일 때만. 공휴일 표는 2030년까지 |
| 이자 | 이자지급방법에 날짜가 직접 적힌 경우만 |

`v2`·`v3` 자료에는 회차별 현재 상태도 들어 있습니다. 공시를 날짜순으로 맞춰 판단하며, 발행사 전체 잔액을 펀드별 보유액으로 나누지 않습니다.

```mermaid
flowchart LR
    P1["정기보고서<br/>잔액·전환가"] --> M["날짜순 대조"]
    P2["만기 전<br/>사채 취득"] --> M
    P3["전환 청구"] --> M
    P4["콜 행사<br/>행사자 지정"] --> M
    P5["전환가 조정"] --> M
    M --> H1["보유 추정"]
    M --> H2["회수 예정<br/>회수 추정"]
    M --> H3["확인 필요<br/>사유 표시"]
```

## 이 저장소의 공시 자료

```mermaid
flowchart LR
    O["OpenDART"] -- "매일 08:30·18:00 수집" --> P["발행 PC<br/>원문 검증<br/>전자서명"]
    P -- "v2·v3 게시" --> G[("이 저장소")]
    G -- "고른 운용사 파일만" --> A["Mezza 앱<br/>서명·해시<br/>검증"]
    A --> L[("내 PC 원장")]
    A -. "등록 직전 재확인" .-> O
```

| 폴더 | 내용 | 쓰는 앱 버전 |
|---|---|---|
| [`v3`](v3/index.json) | CB·BW·EB 운용사별 배정과 일정 | v1.7.0 이상 |
| [`v2`](v2/index.json) | CB 운용사별 배정과 일정 | v1.6.x |
| [`v1`](v1/index.json) | CB 운용사별 배정 (구버전용) | v1.5.1 이하 |

- `index.json`은 전자서명한 목록(기준일, 운용사별 파일 SHA-256)이고, `objects/*.z`는 zlib으로 압축한 JSON입니다. 원문 검증에 실패한 날은 이전 자료를 그대로 둡니다.
- 출처는 [금융감독원 OpenDART](https://opendart.fss.or.kr/) 발행결정 공시입니다. Mezza가 추출·가공한 자료이며 금융감독원의 심사·승인을 받은 서비스가 아닙니다. 원문은 접수번호로 [DART](https://dart.fss.or.kr/)에서 확인하세요.

## 설치와 업데이트

1. `Mezza_Setup.exe`를 실행합니다. `%LOCALAPPDATA%\Programs\Mezza`에 설치되며 Python은 필요 없습니다. 코드 서명이 없어 Windows가 경고를 띄울 수 있습니다.
2. 설치 마지막에 [OpenDART](https://opendart.fss.or.kr/) 인증키(공시 확인·원장 등록에 필요)와 한국투자증권 키(시세, 선택)를 넣습니다. 키는 이 Windows 계정에 암호화해 보관합니다.
3. 실행 중 30분마다 새 버전을 확인합니다. 화면 위 업데이트 버튼에 빨간 점이 보이면 눌러 설치합니다. v1.2.0 이하는 시작 메뉴 **Mezza 설정 → 업데이트 확인**을 한 번 눌러야 합니다.

원장과 설정은 `%LOCALAPPDATA%\MezzaDesk`에만 저장합니다. 운용사 자료를 받을 때는 이 저장소의 파일을 요청하므로, 어떤 파일을 받았는지는 GitHub에 남습니다.

## 자료를 볼 때 주의할 점

- 운용사명을 식별한 배정 내역만 담습니다. 펀드 표에 운용사가 없으면 같은 펀드명이 한 운용사와 함께 적힌 다른 공시를 근거로 추정하고 `inferred`로 표시합니다.
- 발행결정의 배정은 실제 납입이나 현재 보유를 뜻하지 않습니다. 정정·철회나 원문 형식 차이로 빠진 내역이 있을 수 있습니다.
- 계산값(리픽싱, 문장에서 계산한 콜)은 계약서와 대조하세요.
