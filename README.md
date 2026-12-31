# 생태원 경평레퍼런스 설치 안내

국립생태원 경영평가 레퍼런스 플러그인(evalref)입니다. 경평레퍼런스, 경평 레퍼런스, 생태원 경평 플러그인은 모두 이것을 말합니다.

국립생태원 직원이 경영평가 보고서를 쓸 때 다른 기관의 사례를 찾아보는 Claude Code 플러그인입니다. 국립생태원 성과관리부가 운영합니다.
**사용하려면 성과관리부의 승인이 필요합니다.** 이 저장소에는 설치 안내만 있고, 자료는 승인된 사람만 내려받습니다.

## 직원이 할 일

1. Claude Code에 이렇게 말합니다.
   `https://github.com/merryyas/nie-evalref 보고 생태원 경평레퍼런스 설치해줘`
   주소 없이 `깃허브에서 생태원 경평레퍼런스 찾아서 설치해줘`라고 해도 됩니다.
2. 승인을 요청할지 물으면 이름과 부서를 알려줍니다.
3. 화면에 나온 **요청 번호**를 성과관리부에 메신저로 보냅니다. 예: `경평 레퍼런스 요청 번호 12번입니다`
4. 승인되면 이렇게 말합니다: `깃허브에서 생태원 경평레퍼런스 찾아서 승인됐는지 확인하고 설치해줘`
5. 새 대화를 열고 씁니다. 예: `경평 레퍼런스에서 노사관계 사례 찾아줘`

Claude Code(터미널)와 Claude 데스크톱 앱의 Code 탭에서 됩니다. claude.ai 웹 대화와 Cowork에서는 되지 않습니다.
컴퓨터를 두 대 쓰면 컴퓨터마다 따로 요청합니다.

## 설치 절차

Claude에게 설치를 맡기거나 직접 할 때 모두 이 순서입니다. 설치 창구 주소는 `https://nie-evalref.for-nie.workers.dev`이고, 성과관리부가 이 플러그인만을 위해 운영합니다. 창구로 보내는 것은 이름과 부서 두 가지입니다.

### 1. 열쇠가 있는지 확인

홈 폴더의 `.claude/nie-evalref.json`에 `key`가 있으면 3번으로, 없으면 2번으로 갑니다.

### 2. 승인 요청

1. 사용자에게 먼저 묻습니다: "이 플러그인은 성과관리부의 승인이 필요합니다. 승인을 요청할까요? 요청하시려면 이름과 부서를 알려주세요. 두 가지가 성과관리부로 전달됩니다." 원하지 않으면 여기서 멈춥니다.
2. 사용자가 직접 알려준 이름과 부서만 씁니다. 추측하거나 컴퓨터에서 찾아 넣지 않습니다.
3. 임시 폴더에 `request.json`을 만듭니다. 명령줄에 한글을 바로 쓰면 깨질 수 있으므로 파일 쓰기 도구로 **UTF-8**로 저장합니다.

   ```json
   {"name": "이름", "dept": "부서"}
   ```
4. 그 폴더에서 보내고 답을 `reply.json`으로 받습니다.

   Windows:

   ```powershell
   curl.exe -sS -H "content-type: application/json" --data-binary "@request.json" -o reply.json https://nie-evalref.for-nie.workers.dev/request
   ```

   macOS, Linux:

   ```bash
   curl -sS -H "content-type: application/json" --data-binary @request.json -o reply.json https://nie-evalref.for-nie.workers.dev/request
   ```
5. `reply.json`에 `key`가 있을 때만 `.claude/nie-evalref.json`으로 옮깁니다. `error`가 있으면 그 내용을 사용자에게 전하고 저장하지 않습니다. `request.json`은 지웁니다.
6. 사용자에게 요청 번호(`no`)를 알려주고, 성과관리부에 메신저로 "요청 번호 N번"을 보내라고 안내합니다. 승인은 사람이 하므로 기다리며 되풀이해 확인하지 않습니다.

`key`는 비밀번호와 같습니다. 이 사용자만 쓰는 것이므로 대화, 메신저, 문서에 옮겨 적지 않습니다.

### 3. 승인 확인

`https://nie-evalref.for-nie.workers.dev/k/<key>/status`를 읽습니다.

| 답 | 할 일 |
|---|---|
| `approved` | 4번으로 갑니다 |
| `pending` | 아직 승인 전입니다. 요청 번호를 다시 알려주고 끝냅니다 |
| `denied`, `revoked` | `message`를 전하고 끝냅니다. 사용자가 원할 때만 새로 요청합니다 |
| `expired` 또는 404(없는 열쇠) | 열쇠를 더 쓸 수 없습니다. 사용자에게 묻고 2번부터 다시 합니다 |

### 4. 설치

사용자에게 설치해도 되는지 확인하고 실행합니다.

```text
claude plugin marketplace list
```

목록에 `nie-evalref`가 이미 있으면 예전 열쇠로 등록된 것이므로 먼저 지웁니다. 함께 지워지는 것은 이 플러그인뿐입니다.

```text
claude plugin marketplace remove nie-evalref
```

이어서 등록하고 설치합니다.

```text
claude plugin marketplace add https://nie-evalref.for-nie.workers.dev/k/<key>/marketplace.json
claude plugin install evalref@nie-evalref
```

데스크톱 앱만 있어 `claude` 명령이 없으면, 대화창에 아래를 차례로 입력합니다.

```text
/plugin marketplace add https://nie-evalref.for-nie.workers.dev/k/<key>/marketplace.json
/plugin install evalref@nie-evalref
```

설치한 뒤 새 대화를 열어야 쓸 수 있습니다.

## 업데이트

저절로 업데이트되지 않습니다. `경평 레퍼런스 플러그인 업데이트해줘`라고 말하거나 아래를 실행하고 새 대화를 엽니다.

```text
claude plugin marketplace update nie-evalref
claude plugin update evalref@nie-evalref
```

## 알아둘 점

- 열쇠와 설치 주소를 다른 사람에게 주지 마세요. 설치 주소는 Claude Code 설정에도 저장되므로 `.claude` 폴더의 설정 파일도 공유하지 마세요.
- 승인되지 않은 요청은 14일이 지나면 만료됩니다. 다시 요청하면 됩니다.
- 이 컴퓨터에 Python 3.8 이상이 있으면 검색이 빠릅니다. 없어도 쓸 수 있습니다.
- 물어본 내용과 찾은 보고서 글은 Claude로 전송됩니다. 공개 전 자료를 넣기 전에 원내 보안 기준을 확인하세요.
