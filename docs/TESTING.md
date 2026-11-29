# 시험

## 1. 크롬판
- 단위 시험 `make test`. 실제 크롬 시험은 `CLAUDE.md` 「실제 크롬 시험」.

## 2. Safari판 (확인 빌드 `AI 자막 번역 Check`, 번들 ID `io.github.d2ntr5.ai-sub-ko.check`)
만들기: `bash safari/scripts/safari.sh check 1.0.0` → `safari/build/AI 자막 번역 Check.app`. 사용자 설치본은 아직 없음.

| # | 항목 | 기대 |
|---|---|---|
| 1 | 앱 첫 화면 「Safari에서 켜기」 | Safari 설정 › 확장이 열리고 「AI 자막 번역 Check」가 보임. 체크하면 앱으로 돌아왔을 때 1번 줄이 ✓ |
| 2 | YouTube `https://www.youtube.com/watch?v=UF8uR6Z6KLc`, CC English, 툴바 KO › 허용 | Safari 허용 창 → 「항상 허용」 뒤 팝업에 「영어 자막 감지됨」 |
| 3 | ⌥K (키 없음) | 영상 위 단추 「AI 번역·맥」, 한국어 자막이 맥 번역으로 나옴 (앱 확장 TranslationSession) |
| 4 | YouTube 미리 번역 경로 (MAIN world `yt-main.js`) | 팝업 상태 줄에 자막 전체 줄 수(미리 번역 n줄 또는 「자막 전체 받음」). 안 되면 한 줄 번역만 — 결과에 어느 쪽인지 |
| 5 | ⌥O | 영어 원문 보이기 · 숨기기 |
| 6 | 팝업 | 음성 번역 칸 없음, 「크롬」 글자 없음(맥 번역 · Safari), 버전 줄 「v1.0.0 · Safari · macOS」 |
| 7 | 팝업 「AI 자막 번역 앱 › 설정에서 키 넣기」 · 상세 설정 「앱에서 키 넣기」 | 확인 앱 설정 창이 열림 (`aisubko-check://settings`) |
| 8 | 앱 설정 › 엔진: 가짜 Claude 키 `sk-ant-test` 저장 | 동의 창이 뜸. 「안 보내요」 → 저장 안 됨. 「보내도 돼요」(읽음 체크 뒤) → 저장, 팝업 Claude 「키 있음」(15초 안). 정보 탭 「동의 거두기」 → 팝업 Claude 「키 없음」. 끝나면 키 지움 |
| 9 | Safari commands: ⌥L | Safari판은 commands 를 빼서 아무 일도 없어야 함 (확인 전 항목이었던 「Safari 26 commands」는 Safari판에서 쓰지 않음) |

- 정리: 확인 앱 · Safari 시험 탭 닫기, Safari 설정에서 「AI 자막 번역 Check」 끄기, 키체인 시험 키 지움(8번).

## 3. Safari판 제출 전 시험 (제출할 그 빌드 · TestFlight, testing.md 4.4a)
빌드: App Store Connect 앱 6840364960 버전 1.0.0 에 붙은 빌드를 **TestFlight 로 설치** (번들 ID `io.github.d2ntr5.ai-sub-ko`, Check 빌드 아님). 사용자 몫: TestFlight 앱 · 내부 테스트 수락 · Safari 확장 켜기 · youtube.com 허용.

| # | 단계 (모두 실제 클릭, 한 번에 되는지) | 기대 |
|---|---|---|
| 1 | Finder 로 앱 열기 (첫 실행) | 첫 화면, 1번 줄 「Safari에서 켜기」 강조, 확장 상태 꺼짐 |
| 2 | 「Safari에서 켜기」 | Safari 설정 › 확장 이 열리고 「AI 자막 번역」이 보임 (체크는 사용자) |
| 3 | 사용자가 켠 뒤 앱으로 돌아오기 | 1번 줄 ✓ · 확장 상태 켜짐 |
| 4 | YouTube `https://www.youtube.com/watch?v=UF8uR6Z6KLc` 열기 → 툴바 KO 허용(사용자) → **페이지 새로고침** | Safari 는 허용 전 페이지에 콘텐츠 스크립트를 넣지 않음(MDN) |
| 5 | CC 를 **영어**로, ⌥K | 단추 「AI 번역·맥」, 한국어 자막이 실제 대사와 맞게 나옴(30초 이상 · 사진 3장) |
| 6 | 팝업 상태 | 「지금 탭: YouTube 일반 영상」 또는 「영상」(라이브 아님), 자막 줄 「자막 전체 n줄」이면 MAIN world 됨 — 진단 복사의 `ytMain` 값 기록 |
| 7 | CC 를 스페인어로 바꿈 | 번역을 멈추고 「지금 자막(CC)이 영어가 아니에요 (es) …」 안내, 팝업 「영어가 아닌 자막 (es)」(ytMain 이 true 일 때). 다시 영어 → 번역 다시 |
| 8 | ⌥O | 원문 보이기 · 숨기기 |
| 9 | 팝업 「AI 자막 번역 앱 › 설정에서 키 넣기」 (설정 창을 정보 탭으로 열어 둔 채) | 설정 창이 **엔진 탭**으로 앞에 옴 |
| 10 | 앱 설정 › 엔진: Claude 키 `sk-ant-test` 저장 → 동의 창 → 「안 보내요」 → 다시 저장 → 「보내도 돼요」 → 정보 › 「동의 거두기」 → 키 지움 | 2장 8번과 같음 |
| 11 | 도움말 › 「Safari에서 데모 영상 열기」 (기본 브라우저가 크롬이어도) | Safari 에서 5번 영상이 열림 |
| 12 | 확장이 켜진 상태에서 첫 화면 1번 줄 「Safari 설정 열기」 | Safari 설정 › 확장이 열림 |
