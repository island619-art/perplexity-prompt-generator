# 작업 규칙

## 백업은 내용까지 대조한 뒤에만 "완료"라고 말한다

**규칙**
파일을 다른 곳(구글 드라이브, 노션 첨부, 다른 저장소 등)에 백업하거나 옮긴 뒤에는 원본과 **내용이 똑같은지 대조**한다. 대조가 끝나기 전에는 "백업 완료", "정상적으로 올라갔다", "확인했다"라고 말하지 않는다.

**왜 생긴 규칙인가 (2026-09-25)**
`maum-card/index.html`을 구글 드라이브(나만의_비서 › 프로그램 › 마음 한장 카드 만들기)에 백업하면서, 파일 내용을 손으로 옮겨 올린 뒤 **파일 크기(54,265바이트)가 같다는 것만 보고** "정상적으로 올라간 것으로 확인했다"고 말했다. 크기가 같아도 글자가 같은 길이의 다른 글자로 바뀌면 알아챌 수 없다. 결국 사용자에게는 확인되지 않은 백업을 확인된 것처럼 전달했다.

**언제 적용하나**
- 구글 드라이브·노션·다른 서비스에 파일을 올리거나 백업할 때
- 파일 내용을 도구 호출에 직접 옮겨 적어서 전달할 때 (복사 과정에서 글자가 바뀔 수 있음)
- 사용자가 "백업", "저장", "옮겨 줘", "올려 줘"라고 요청할 때

**어떻게 대조하나**
1. 올리기 전에 원본의 크기와 `sha256sum` 값을 적어 둔다.
2. 올린 뒤 그 파일을 다시 내려받는다(드라이브는 `download_file_content` 또는 `read_file_content`). 받은 내용을 로컬 파일로 저장해서 `sha256sum` 또는 `diff`로 원본과 비교한다.
3. 값이 같으면 "내용까지 대조 완료"라고 보고한다.
4. 대조할 방법이 없거나 일부만 대조했다면, 확인한 범위를 그대로 말한다. 예: "크기만 확인했고 내용 대조는 못 했어요". 이 경우 GitHub처럼 원본이 그대로 남아 있는 곳의 링크를 함께 알려 준다.

## 연결 정보 (2026-12-11 기준)

마음 한장 카드 만들기(`maum-card/`)가 어디에 어떻게 연결돼 있는지 적어 둔다. 이 저장소에서 작업할 때 먼저 확인한다.

| 항목 | 값 |
|---|---|
| 원본 코드 | GitHub `island619-art/perplexity-prompt-generator` › `maum-card/index.html` |
| 앱 주소 (Vercel) | https://maum-card-eosin.vercel.app/ |
| Vercel 프로젝트 | `maum-card` (팀 island619-1874), 루트 폴더 `maum-card`, GitHub `main`과 연결 |
| 예전 주소 (GitHub Pages) | https://island619-art.github.io/perplexity-prompt-generator/maum-card/ → 블로그 페이지로 자동 이동 (`index.html` 맨 위 스크립트, github.io 주소에서만 동작. Vercel·블로그 iframe 안에서는 이동하지 않아야 무한 이동이 생기지 않음) |
| 블로그 페이지 | https://jessieworks.com/maum-card/ (워드프레스 페이지 ID 624) |
| 블로그 목차 | https://jessieworks.com/ai-automation/ (페이지 ID 368) 「따라하기 목차」 4번 |

**배포 방식**: `main`에 합치면 Vercel이 자동으로 다시 배포한다. 따로 업로드할 필요 없다.

**블로그 연결 구조 (2번 「ChatGPT 실무 프롬프트」와 같은 방식)**
- 앱을 블로그 페이지 안에 `iframe`으로 끼워 넣는다. 그래서 블로그 상단 메뉴(홈)가 그대로 보이고, 위쪽 띠에 「새 창에서 크게 열기 ↗」 링크가 있다.
- 블로그 목차의 링크는 앱 주소가 아니라 **블로그 페이지 주소**(jessieworks.com/…)를 가리킨다.
- 같은 방식으로 3번 「AI 실전 키트」도 https://jessieworks.com/ai-practical-kit/ (페이지 ID 625)에 넣었다. 이 페이지는 Vercel 프로젝트 `jessica-ai-practical-kit`의 고정 주소 https://jessica-ai-practical-kit.vercel.app/ 를 끼워 넣는다. 이 앱은 GitHub와 연결되지 않은 CLI 배포라 이 저장소에 원본이 없다.

**주의**
- Vercel 새 프로젝트는 기본으로 「Vercel 로그인한 사람만 보기」(Vercel Authentication) 보호가 켜진다. 블로그 방문자가 보려면 프로젝트 설정에서 꺼야 한다. `maum-card`는 2026-12-11에 껐다.
- 블로그 목차에 Vercel의 배포별 주소(`…-3wp3fcs7c-…vercel.app`처럼 중간에 무작위 글자가 있는 주소)를 넣지 않는다. 그 배포에 고정돼서 새 버전이 반영되지 않는다. 프로젝트 고정 주소나 블로그 페이지 주소를 쓴다.

## 부르는 이름

| 사용자가 하는 말 | 뜻 |
|---|---|
| 제시홈 | 블로그 https://jessieworks.com/ (워드프레스, Jetpack 연결, site ID `256841514`). 고칠 때는 WordPress.com 도구에 이 ID를 쓴다. |
| 제시홈시트 | 아래 「홈페이지 링크 목록」 구글 시트 |

「제시홈시트」는 「제시홈」으로 시작하지만 다른 것이다. 「시트」가 붙으면 시트, 없으면 홈페이지로 본다.

## 홈페이지 링크 목록 시트 (2026-12-11부터)

jessieworks.com에 올리는 앱·페이지 링크는 구글 시트 「JessieWorks 홈페이지 링크 목록」이 기준이다. 사용자가 시트에 한 줄을 추가하면, 그 줄을 보고 홈페이지에 반영한다.

- 시트: https://docs.google.com/spreadsheets/d/1r1f6y0C-zwOZs9NenACc_zz845A6ovCkPN7_4KlsRQE/edit?pli=1&gid=0#gid=0 (드라이브 나만의_비서 › 프로그램, 스프레드시트 ID `1r1f6y0C-zwOZs9NenACc_zz845A6ovCkPN7_4KlsRQE`)
- **부르는 이름: 「제시홈시트」.** 사용자가 「제시홈시트」라고 하면 이 시트를 뜻한다. 다른 시트를 찾지 말고 위 주소(ID)로 바로 연결한다. 「제시홈시트 반영해 줘」는 「시트 반영해 줘」와 같다.
- 「링크 목록」 탭 열: 표시 위치 | 순서 | 표시 이름 | 블로그 페이지 | 앱 주소 | 원본·배포 | 만든 날 | 반영 상태 | 메모
- **사용자는 앱 주소(E열)만 넣는다 (2026-12-11 결정).** 「시트 반영해 줘」라고 하면, 앱 주소는 있고 반영 상태가 비었거나 「반영 대기」인 줄을 모두 처리한다.
  1. 표시 이름이 비었으면 앱 화면의 `<title>`을 쓴다 (Vercel 앱은 `web_fetch_vercel_url`로 읽는다). 읽을 수 없으면 사용자에게 이름만 묻는다.
  2. 표시 위치가 비었으면 「AI 자동화 › 따라하기 목차」(페이지 ID 368), 순서는 그 목차의 마지막 번호 + 1.
  3. Vercel 앱이면 프로젝트의 Vercel Authentication 보호가 꺼져 있는지 확인한다. 켜져 있으면 방문자가 볼 수 없으니 끄고, 끈 사실을 보고한다.
  4. 2번 페이지와 같은 iframe 블로그 페이지를 공개로 만든다. 사이드바·제목을 숨기는 `body.page-id-<새 ID>` CSS를 같은 블록에 넣는다 (624·625 페이지 참고). 페이지 ID는 만든 뒤에야 나오므로, 만든 다음 CSS의 ID를 채워 한 번 더 저장한다.
  5. 목차 목록 블록에 새 항목을 넣고, 저장 뒤 다시 읽어 확인한다.
  6. 그 줄의 표시 위치·순서·표시 이름·블로그 페이지·원본·배포(알 수 있으면)·만든 날(반영한 날)을 채우고 반영 상태를 「반영됨」으로 바꾼다. 시트를 다시 읽어 확인한다.
- 반영 상태가 「숨김」인 줄은 홈페이지 목차에서 내린다 (블로그 페이지는 지우지 않고 남겨 둔다).
- 시트는 저절로 감시되지 않는다. 사용자가 말해야 반영한다.
- 새 앱은 2번 「ChatGPT 실무 프롬프트」처럼 블로그 페이지에 iframe으로 끼워 넣는 것이 기본이다 (위 「블로그 연결 구조」 참고).
- 「블로그 페이지」 탭은 WordPress에서 불러온 기록이다. 다시 불러오면 Data Sources 탭에 새 줄을 추가하고 옛 줄 Notes에 superseded라고 적는다.

## 전자책 작업실 (ebook-studio, 2026-12-11)

| 항목 | 값 |
|---|---|
| 원본 코드 | 이 저장소 `ebook-studio/` (`index.html`이 `classic.html`을 불러온다) |
| 앱 주소 | https://ebook-studio-jessica.vercel.app/ |
| Vercel 프로젝트 | `ebook-studio-jessica` (팀 island619-1874). 처음엔 CLI로 올렸던 프로젝트라 **GitHub와 자동 연결은 안 돼 있다** |
| AI 방식 (2026-12-12~) | 방문자가 「AI 연결 설정」에 **자기 OpenAI API 키**를 넣으면, 페이지 안에서 바로 OpenAI Responses API(`/v1/responses`, 기본 모델 `gpt-6.1-terra`, `store:false`)로 원고를 쓴다. 키는 그 브라우저의 localStorage(`ebook-openai-key`)에만 저장된다. ChatGPT 새 탭 + 답 붙여넣기 방식은 사용자 요청으로 지웠다. ChatGPT 로그인(구독)을 다른 웹페이지에서 빌려 쓰는 공식 방법은 없다 |

**배포 방법**: `ebook-studio/`를 고쳐 `main`에 합친 뒤, Vercel `create_deployment`로 배포한다. 값은 `gitSource` = github island619-art/perplexity-prompt-generator `main`, `projectSettings.rootDirectory` = `ebook-studio`, `target` = production이다. 배포 뒤 라이브 `classic.html`의 sha1이 저장소 파일과 같은지 대조한다.
