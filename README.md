# 리뷰요정 (review-yojeong)

한국어 | [English](README.en.md)

오늘 작업에서 **몰라서 한 질문**, **로그에서 난 오류와 고친 방법**, **직접 단 코드 주석**을 모아 "오늘 복습하고 기억할 것"으로 정리해 주는 Claude Code 스킬입니다. 결과는 `REVIEW.md`에 날짜별로 쌓입니다.

## 왜 만들었나

공부하거나 코딩하다 보면 막힌 것을 해결하고도 다음 날 같은 곳에서 또 막힙니다. 해결한 내용이 대화, 터미널 로그, 코드 주석에 흩어져 있기 때문입니다. 리뷰요정은 이 세 곳을 한 번에 훑어 하루치 오답노트를 만들어 줍니다.

## 설치

설치 방법은 두 가지입니다. 하나만 고르세요.

### 방법 1. Claude Code 플러그인 마켓플레이스

Claude Code 안에서 입력합니다.

```
/plugin marketplace add Hyo-gyeong/review-yojeong
/plugin install review-yojeong@review-yojeong-marketplace
```

Claude Code 2.1.275 이상이면 한 줄로도 됩니다.

```
/plugin install review-yojeong --marketplace Hyo-gyeong/review-yojeong
```

### 방법 2. npx skills

```bash
npx skills add Hyo-gyeong/review-yojeong
```

| 목적 | 명령어 |
|---|---|
| 현재 프로젝트에만 설치 | `npx skills add Hyo-gyeong/review-yojeong -p` |
| 모든 프로젝트에 설치(전역) | `npx skills add Hyo-gyeong/review-yojeong -g` |
| Claude Code에만 설치 | `npx skills add Hyo-gyeong/review-yojeong -a claude-code` |
| 설치 전에 목록만 확인 | `npx skills add Hyo-gyeong/review-yojeong -l` |

설치 후 새 세션을 시작하면 스킬이 인식됩니다.

## 사용법

Claude Code에서 아래처럼 말하면 스킬이 동작합니다.

- `복습 정리해줘`
- `오늘 배운 것 정리해줘`
- `오답노트 만들어줘`
- `오늘 실수한 것 복습용으로 정리해줘`

로그 파일이 있으면 경로를 함께 알려 주세요.

```
오늘 배운 것 정리해줘. 로그는 logs/train.log 에 있어.
```

## 사용 예시

### 입력 (오늘 있었던 일)

- 사용자 질문: "`.env`는 왜 `.gitignore`에 넣어야 해요?"
- 로그: `ModuleNotFoundError: No module named 'dotenv'` → `pip install python-dotenv`로 해결
- 직접 단 주석: `# 키는 코드에 쓰지 않고 환경변수로 읽는다`

### 출력 (`REVIEW.md`)

```markdown
## 2026-12-17

### 내가 몰랐던 것
- `.env`를 `.gitignore`에 넣는 이유: 비밀 키가 git 기록에 올라가면 지워도 기록에 남기 때문입니다.

### 오류와 해결
- 오류: `ModuleNotFoundError: No module named 'dotenv'`
  - 원인: 패키지 이름(`python-dotenv`)과 import 이름(`dotenv`)이 다릅니다.
  - 해결: `pip install python-dotenv`

### 내가 단 주석
- `# 키는 코드에 쓰지 않고 환경변수로 읽는다` → 비밀 값은 코드와 분리한다는 원칙

### 오늘 꼭 기억할 것
1. 비밀 키는 `.env`에 두고 `.gitignore`에 넣는다.
2. pip 설치 이름과 import 이름은 다를 수 있다.

### 자가 점검 질문
- 키를 실수로 커밋했다면 어떤 문제가 생길까요?
- `python-dotenv`를 설치하고 `import`할 때 이름이 왜 다를까요?
```

## 동작 원리

1. **수집**: 대화에서 질문을, 로그와 터미널 출력에서 오류와 수정을, `git diff`에서 추가된 주석 줄을 찾습니다.
2. **확인**: 주석은 누가 썼는지 구분할 수 없어서 후보 목록을 보여 드리고, 직접 쓰신 것만 기록합니다.
3. **기록**: `REVIEW.md` 맨 위에 오늘 날짜 섹션을 추가합니다. 기존 내용은 지우지 않습니다.

## 로그 수집 방법과 권한

리뷰요정은 **사용자가 허용한 권한까지만** 읽습니다. 시작할 때 `이번 수집 범위: 2단계(명령 실행)`처럼 한 줄로 알리고, 결과의 `REVIEW.md`에도 읽은 곳과 못 읽은 곳을 적습니다.

| 단계 | 필요한 권한 | 수집 방법 |
|---|---|---|
| 0. 대화만 | 도구 권한 없음 | 현재 대화와 직접 붙여넣은 로그만 사용합니다. |
| 1. 파일 읽기 | Read, Glob, Grep | 과제 디렉터리에서 `*.log`, `logs/`, `*.err`, `nohup.out`, `output.txt`를 찾고, 오늘 수정된 파일을 먼저 읽습니다. `Error`, `Exception`, `Traceback`, `FAILED` 같은 줄을 앞뒤 5줄과 함께 봅니다. |
| 2. 명령 실행 | Bash 또는 PowerShell | 읽기 전용 명령으로 `git diff -U0`, `git diff --cached -U0`를 보고, 로그는 끝 200줄만 읽습니다. (`tail -n 200 <파일>` 또는 `Get-Content <파일> -Tail 200`) |
| 3. 지정 경로 확장 | 과제 디렉터리 밖 읽기 허용 | 사용자가 **직접 지정한** 밖의 경로만 추가로 읽습니다. |

### 권한이 모자라면

- 권한을 미리 묻지 않고 가장 가벼운 읽기부터 시도합니다. 거부되면 한 단계 낮춥니다.
- 거부된 읽기를 다른 도구로 우회하지 않고, 권한 검사를 끄라고 요청하지 않습니다.
- 못 읽은 것은 알려 드립니다. 이때는 오류 메시지를 붙여넣으시면 됩니다.

### 권한이 있어도 읽지 않는 것

- `.env`, `*.key`, `*.pem`, `credentials*`, `secrets*` 같은 비밀 파일
- 지정하지 않은 과제 디렉터리 밖의 경로
- 대화 기록 파일(예: Claude Code 세션 기록): 위치를 알려 주며 요청할 때만 읽습니다. 위치와 형식은 [확인 필요]입니다.

### 권한 설정 예시

Claude Code의 `settings.json`에서 허용 범위를 조절합니다. 아래는 로그를 읽고 `git diff`만 허용하는 예입니다. 정확한 규칙 문법은 Claude Code 문서로 확인하세요. [확인 필요]

```json
{
  "permissions": {
    "allow": ["Read(./logs/**)", "Bash(git diff:*)", "Bash(tail:*)"]
  }
}
```

## 폴더 구조

```
review-yojeong/
├── SKILL.md       # 스킬 본체, 한국어 (설치되는 파일)
├── SKILL.en.md    # 스킬 영문 버전 (참고용, 설치되지 않음)
├── README.md      # 이 문서
└── README.en.md   # 영문 README
```

영문 스킬을 쓰려면 설치된 `SKILL.md`를 `SKILL.en.md` 내용으로 바꾸세요. 설치 도구는 `SKILL.md`만 스킬로 인식합니다.

## 개인정보와 키 보호

- `.env` 값, API 키, 토큰, 비밀번호는 `REVIEW.md`에 쓰지 않습니다. 로그에 섞여 있으면 `***`로 가립니다.
- 스킬은 `git add`, `git commit`, `git push`를 실행하지 않습니다.
- 그래도 `REVIEW.md`를 공개 저장소에 올리기 전에는 내용을 한 번 훑어 보세요.

## 업데이트와 삭제

```bash
npx skills update            # 설치한 스킬 모두 최신으로
npx skills remove review-yojeong   # 삭제
```

## 한계

- 재료가 없는 항목은 "없음"으로 적습니다. 지어내지 않습니다.
- 직접 단 주석인지는 사용자가 확인해야 합니다.
- git 저장소가 아니면 주석 수집은 건너뜁니다.
- 로그 파일 경로를 모르면 물어봅니다.
- 읽기 권한이 없으면 사용자가 로그를 붙여넣어야 합니다.

## 라이선스

[MIT](LICENSE) © 2026 Hyo-gyeong
