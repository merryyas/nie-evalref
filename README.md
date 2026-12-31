# 생태원 경평레퍼런스 설치 안내

국립생태원 경영평가 레퍼런스 플러그인(evalref)입니다. 경평레퍼런스, 경평 레퍼런스, 생태원 경평 플러그인은 모두 이것을 말합니다.

국립생태원 직원이 경영평가 보고서를 쓸 때 다른 기관의 사례를 찾아보는 Claude Code 플러그인입니다.
**사용하려면 성과관리부의 승인이 필요합니다.** 이 저장소에는 설치 안내만 있고, 자료는 승인된 사람만 내려받습니다.

## 직원이 할 일

1. Claude Code에 이렇게 말합니다: `깃허브에서 생태원 경평레퍼런스 찾아서 설치해줘`
   찾지 못하면 주소를 함께 말합니다: `https://github.com/merryyas/nie-evalref 보고 생태원 경평레퍼런스 설치해줘`
2. 승인을 요청할지 물으면 이름과 부서를 알려줍니다.
3. 성과관리부에 메신저로 요청했다고 알립니다.
4. 승인되면 이렇게 말합니다: `깃허브에서 생태원 경평레퍼런스 찾아서 승인됐는지 확인하고 설치해줘`
5. 새 대화를 열고 씁니다. 예: `경평 레퍼런스에서 노사관계 사례 찾아줘`

## Claude가 할 일

사용자가 이 플러그인의 설치를 부탁했을 때 아래 순서를 따릅니다. 창구 주소는 `https://nie-evalref.for-nie.workers.dev`입니다.

### 1. 열쇠가 있는지 본다

홈 폴더의 `.claude/nie-evalref.json`을 읽습니다. 있으면 3번으로, 없으면 2번으로 갑니다.

### 2. 승인을 요청한다

1. 사용자에게 묻습니다: "이 플러그인은 성과관리부의 승인이 필요합니다. 승인을 요청할까요? 요청하시려면 이름과 부서를 알려주세요. 두 가지가 성과관리부로 전달됩니다."
2. 사용자가 직접 알려준 이름과 부서만 씁니다. 추측하거나 컴퓨터에서 찾아 넣지 않습니다. 거절하면 여기서 멈춥니다.
3. 아래 내용을 **UTF-8 파일**로 저장합니다. 명령줄에 한글을 바로 쓰면 깨질 수 있습니다.

   ```json
   {"name": "이름", "dept": "부서"}
   ```
4. 보냅니다. Windows PowerShell에서는 `curl` 대신 `curl.exe`를 씁니다.

   ```text
   curl.exe -sS -X POST -H "content-type: application/json" --data-binary "@request.json" https://nie-evalref.for-nie.workers.dev/request
   ```
5. 답으로 온 JSON을 그대로 `.claude/nie-evalref.json`에 저장합니다. 그 안의 `key`는 이 사용자만의 열쇠이므로 화면에 보여주지 않습니다. 저장한 뒤 `request.json`은 지웁니다.
6. 사용자에게 요청 번호(`no`)를 알려주고, 성과관리부에 메신저로 알리라고 안내한 뒤 끝냅니다. 승인을 기다리며 되풀이해 확인하지 않습니다.

### 3. 승인됐는지 확인한다

`https://nie-evalref.for-nie.workers.dev/k/<key>/status`를 읽습니다.

| status | 할 일 |
|---|---|
| `approved` | 4번으로 간다 |
| `pending` | 아직 승인 전이라고 알리고 끝낸다 |
| `denied`, `revoked` | `message`를 전하고 끝낸다. 사용자가 원할 때만 새로 요청한다 |

### 4. 설치한다

```text
claude plugin marketplace add https://nie-evalref.for-nie.workers.dev/k/<key>/marketplace.json
claude plugin install evalref@nie-evalref
```

`claude` 명령이 없으면 사용자에게 대화창에 `/plugin marketplace add …`, `/plugin install evalref@nie-evalref`를 차례로 넣으라고 안내합니다.
끝나면 새 대화를 열어야 쓸 수 있다고 알려줍니다.

### 업데이트

```text
claude plugin marketplace update nie-evalref
claude plugin update evalref@nie-evalref
```

## 알아둘 점

- 열쇠와 설치 주소는 다른 사람에게 주지 마세요. 사용자마다 따로 요청합니다.
- 이 컴퓨터에 Python 3.8 이상이 있으면 검색이 빠릅니다.
