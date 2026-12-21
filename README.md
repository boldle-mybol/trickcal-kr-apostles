# 트릭컬 리바이브 사도 정보 수집 데이터베이스

`characters.json`은 사도와 속성 데이터를 저장하는 JSON 파일입니다.

## 데이터 형식

루트는 사도 객체의 배열입니다.

```json
[
  {
    "id": "gabia",
    "name": "가비아",
    "aliases": [],
    "attributes": {
      "personality": "innocent",
      "race": "elemental",
      "role": "supporter",
      "position": "middle",
      "attackType": "magic"
    }
  }
]
```

현재 파일에는 140명의 사도가 있으며, 모든 `id`는 고유합니다.

## 필드

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `id` | `string` | 예 | 사도의 고유 식별자 |
| `name` | `string` | 예 | 사도의 정식 이름 |
| `aliases` | `string[]` | 예 | 검색에 사용할 별칭 목록 |
| `attributes` | `object` | 예 | 다섯 속성을 모두 포함하는 객체 |

### `id`

- 전체 파일에서 중복되지 않아야 합니다.
- 기존 사도의 `id`는 변경하지 않습니다.

### `name`

- 화면에 표시할 사도의 정식 이름입니다.
- 빈 문자열이나 공백만 있는 문자열은 허용하지 않습니다.

### `aliases`

- 검색에 사용할 별칭 문자열 배열입니다.
- 별칭이 없으면 빈 배열 `[]`을 사용합니다.
- 별칭은 정답 판단의 기준이 아니라 검색 보조 데이터입니다.

### `attributes`

다음 다섯 키가 모두 필요합니다. JSON에는 영어 코드를 사용하며, 한글 표시는 소비 애플리케이션에서 매핑합니다.

#### `personality` — 성격

| 값 | 의미 |
| --- | --- |
| `innocent` | 순수 |
| `composed` | 냉정 |
| `mad` | 광기 |
| `vivacious` | 활발 |
| `depressed` | 우울 |
| `resonance` | 공명 |

#### `race` — 종족

| 값 | 의미 |
| --- | --- |
| `sprite` | 요정 |
| `witch` | 마녀 |
| `elf` | 엘프 |
| `werebeast` | 수인 |
| `elemental` | 정령 |
| `phantom` | 유령 |
| `dragon` | 용족 |
| `mystic` | 미스틱 |

#### `role` — 역할

| 값 | 의미 |
| --- | --- |
| `tank` | 탱커 |
| `dealer` | 딜러 |
| `supporter` | 서포터 |

#### `position` — 배치열

| 값 | 의미 |
| --- | --- |
| `front` | 전열 |
| `middle` | 중열 |
| `back` | 후열 |
| `all` | 모든열 |

#### `attackType` — 공격 방식

| 값 | 의미 |
| --- | --- |
| `physical` | 물리 |
| `magic` | 마법 |

## 수정 규칙

AI 코딩 도구나 사람이 데이터를 수정할 때는 다음 규칙을 지킵니다.

1. 루트는 배열로 유지합니다.
2. 모든 사도에 `id`, `name`, `aliases`, `attributes`를 포함합니다.
3. `id`는 전체 파일에서 중복되지 않게 합니다.
4. 기존 사도의 `id`를 변경하지 않습니다.
5. `name`은 빈 문자열이 아니어야 합니다.
6. `aliases`는 문자열 배열이어야 합니다.
7. `attributes`의 다섯 키를 모두 포함합니다.
8. 속성 값은 허용 목록에 있는 코드와 정확히 일치해야 합니다.
9. 대소문자와 철자를 임의로 바꾸지 않습니다.
10. `image` 필드를 추가하지 않습니다.
11. 기존 속성을 변경할 때는 과거 기록과 호환성을 확인합니다.

## 사도 추가 예시

새 사도는 배열에 객체를 추가합니다.

```json
{
  "id": "apostle_141",
  "name": "새 사도",
  "aliases": [],
  "attributes": {
    "personality": "composed",
    "race": "elf",
    "role": "dealer",
    "position": "back",
    "attackType": "physical"
  }
}
```

추가 전에는 `id` 중복, 필수 필드, 속성 코드, JSON 쉼표를 확인합니다.

## 검증

변경 후에는 최소한 다음 항목을 검사합니다.

- JSON 파싱 성공
- 루트가 배열
- 모든 요소가 객체
- 모든 `id`가 고유
- `id`, `name`, `aliases`, `attributes`가 존재
- `name`이 빈 문자열이 아닌지
- `aliases`가 문자열 배열
- `attributes`의 다섯 키가 존재
- 속성 값이 허용 목록에 포함
- `image` 필드가 없음

Node.js 검증 예시입니다.

```bash
node <<'NODE'
const fs = require("fs");

const chars = JSON.parse(fs.readFileSync("characters.json", "utf8"));
const allowed = {
  personality: ["innocent", "composed", "mad", "vivacious", "depressed", "resonance"],
  race: ["sprite", "witch", "elf", "werebeast", "elemental", "phantom", "dragon", "mystic"],
  role: ["tank", "dealer", "supporter"],
  position: ["front", "middle", "back", "all"],
  attackType: ["physical", "magic"],
};

if (!Array.isArray(chars)) throw new Error("루트는 배열이어야 합니다.");
if (new Set(chars.map((c) => c.id)).size !== chars.length) {
  throw new Error("id가 중복됩니다.");
}

for (const c of chars) {
  if (!c || typeof c !== "object") throw new Error("사도는 객체여야 합니다.");
  if (typeof c.id !== "string" || !c.id) throw new Error("유효하지 않은 id");
  if (typeof c.name !== "string" || !c.name) throw new Error(`${c.id}: 유효하지 않은 name`);
  if (!Array.isArray(c.aliases) || c.aliases.some((v) => typeof v !== "string")) {
    throw new Error(`${c.id}: aliases는 문자열 배열이어야 합니다.`);
  }
  for (const [key, values] of Object.entries(allowed)) {
    if (!c.attributes || !values.includes(c.attributes[key])) {
      throw new Error(`${c.id}: 잘못된 ${key}`);
    }
  }
  if ("image" in c) throw new Error(`${c.id}: image 필드는 사용하지 않습니다.`);
}

console.log(`검증 완료: ${chars.length}개 사도`);
NODE
```

## 소비 애플리케이션 가이드

애플리케이션은 다음 순서로 데이터를 처리하는 것을 권장합니다.

1. UTF-8로 파일을 읽고 JSON을 파싱합니다.
2. 루트 배열과 필수 필드를 검증합니다.
3. `id`를 키로 하는 맵을 만들고 중복을 검사합니다.
4. 속성 코드를 한글 표시값으로 변환합니다.
5. 검색 시 `name`과 `aliases`를 함께 사용합니다.
6. 정답 후보로 사용할 때는 `id`와 `attributes`를 기준으로 처리합니다.

## AI 코딩 프롬프트

AI 코딩 도구에 이 저장소를 추가할 때는 아래 프롬프트를 사용합니다.

```text
다음 저장소를 코딩 컨텍스트에 포함해 주세요.

https://github.com/boldle-mybol/trickcal-kr-apostles

이 저장소의 `characters.json`을 캐릭터 데이터의 기준(source of truth)으로 사용합니다.
코드를 작성하기 전에 저장소의 `README.md`와 `characters.json`을 먼저 읽고,
다음 규칙을 반드시 지켜 주세요.

1. `characters.json`의 루트는 캐릭터 객체 배열입니다.
2. 각 캐릭터에는 `id`, `name`, `aliases`, `attributes`가 있어야 합니다.
3. `id`는 전체 데이터에서 고유해야 하며 기존 `id`를 변경하지 않습니다.
4. `aliases`는 문자열 배열이며 별칭이 없으면 `[]`를 사용합니다.
5. `attributes`에는 `personality`, `race`, `role`, `position`, `attackType`가 모두 있어야 합니다.
6. 속성 값은 README에 정의된 영어 코드만 사용합니다.
7. 한글 표시는 JSON 값이 아니라 애플리케이션의 표시 매핑으로 변환합니다.
8. `image` 필드는 추가하지 않습니다.
9. 데이터를 수정할 때는 JSON 구문, `id` 중복, 필수 필드, 속성 코드 허용 목록을 검증합니다.
10. 기존 데이터의 의미를 추측하지 말고, 불확실한 내용은 질문하거나 README와 JSON을 확인합니다.

요청한 작업:
[여기에 구현할 기능이나 변경 내용을 작성]

완료 조건:
- 요청한 기능이 정상 동작한다.
- `characters.json`의 스키마와 허용 값을 깨뜨리지 않는다.
- 데이터 수정이 필요하면 변경 전후의 검증 결과를 설명한다.
- 변경한 파일과 주요 변경 이유를 간단히 요약한다.
```

프롬프트의 `[여기에 구현할 기능이나 변경 내용을 작성]` 부분을 실제 작업으로 바꿔 사용합니다.

### 기존 프롬프트에 추가하는 형태

이미 작성한 프롬프트가 있는 경우에는 아래 내용을 그 프롬프트 끝에 추가합니다.

```text
추가 컨텍스트:
https://github.com/boldle-mybol/trickcal-kr-apostles

위 저장소를 캐릭터 데이터의 기준(source of truth)으로 사용해 주세요.
작업을 시작하기 전에 해당 저장소의 README.md와 characters.json을 읽고,
아래 규칙을 기존 요청과 함께 적용해 주세요.

- characters.json의 루트는 캐릭터 객체 배열입니다.
- 각 캐릭터는 id, name, aliases, attributes를 포함합니다.
- id는 전체 데이터에서 고유하며 기존 id를 변경하지 않습니다.
- aliases는 문자열 배열이며 별칭이 없으면 []를 사용합니다.
- attributes에는 personality, race, role, position, attackType이 모두 있어야 합니다.
- 속성 값은 README에 정의된 영어 코드만 사용합니다.
- 한글 표시는 JSON 값이 아니라 애플리케이션의 표시 매핑으로 변환합니다.
- image 필드는 추가하지 않습니다.
- 데이터 수정 시 JSON 구문, id 중복, 필수 필드, 속성 코드 허용 목록을 검증합니다.
- 확실하지 않은 데이터 의미는 추측하지 않고 README와 JSON을 확인합니다.

기존 요청의 완료 조건에 다음을 추가합니다.
- characters.json의 스키마와 허용 값을 깨뜨리지 않았는지 확인한다.
- 데이터 변경이 있으면 변경 전후 검증 결과를 설명한다.
- 변경한 파일과 주요 변경 이유를 간단히 요약한다.
```

## Git Submodule 연동 및 데이터 동기화

이 저장소를 외부 팬게임이나 애플리케이션의 공용 데이터 저장소로 사용할 때는 다음 두 가지 방식 중 하나를 선택할 수 있습니다. 두 방식 모두 원본 JSON을 직접 복사하거나 게임 실행 중 외부 서버에서 다운로드할 필요가 없습니다.

| 방식 | 데이터 갱신 | 적합한 경우 |
| --- | --- | --- |
| Git Submodule | 개발자가 필요할 때 수동으로 갱신 | 업데이트 시점을 직접 제어하고 싶은 프로젝트 |
| Git Submodule + GitHub Actions | 정해진 주기에 확인하고 자동으로 갱신 | 최신 데이터를 지속적으로 반영하고 싶은 프로젝트 |

예시에서는 팬게임 내 서브모듈 경로를 `data/characters`로 가정합니다. 기존 프로젝트의 구조에 맞게 경로를 조정할 수 있습니다.

### 방법 1. Git Submodule만 사용

Git Submodule을 이용하면 데이터 저장소를 팬게임 저장소의 하위 디렉터리에 연결하고, 팬게임에서 사용하는 데이터 버전을 특정 Git 커밋으로 고정할 수 있습니다.

팬게임 저장소의 루트에서 다음 명령을 실행합니다.

```bash
git submodule add -b main https://github.com/boldle-mybol/trickcal-kr-apostles.git data/characters
git add .gitmodules data/characters
git commit -m "Add character data submodule"
```

팬게임은 `data/characters/characters.json`을 로컬 파일로 읽습니다. 새로 복제한 프로젝트에서는 서브모듈도 함께 초기화합니다.

```bash
git clone --recurse-submodules <팬게임_저장소_URL>
```

이미 팬게임을 복제한 경우:

```bash
git submodule update --init --recursive
```

최신 데이터를 반영하려면 다음 명령으로 원격 브랜치의 최신 커밋을 가져옵니다.

```bash
git submodule update --init --remote --checkout -- data/characters
```

새 JSON의 스키마 및 허용값, 게임과의 호환성을 검증한 후 변경된 서브모듈 참조를 팬게임 저장소에 기록합니다.

```bash
git add data/characters
git commit -m "Update character data"
```

배포된 게임에 반영하려면 팬게임의 빌드 및 배포를 다시 실행합니다. 일반적인 `git pull` 또는 서브모듈 초기화만으로는 공용 데이터 저장소의 최신 커밋을 항상 가져오는 것이 아닙니다.

#### AI 코딩 프롬프트 — Git Submodule

아래 프롬프트는 기존 AI 코딩 프롬프트에 추가하거나, 새로운 팬게임 프로젝트에서 단독으로 사용할 수 있습니다.

```text
캐릭터 데이터 저장소:
https://github.com/boldle-mybol/trickcal-kr-apostles

이 저장소의 characters.json을 내 애플리케이션의 공용 캐릭터 데이터로 사용하고 싶습니다.
Git Submodule 방식으로 연동해 주세요.

1. 작업 전에 현재 프로젝트의 Git 상태, 폴더 구조, 빌드 방식,
   데이터 로딩 코드를 확인합니다.
2. 공용 저장소의 README.md와 characters.json을 읽고,
   데이터 형식 및 허용 속성값을 파악합니다.
3. 이미 동일한 서브모듈이 등록되어 있다면 재사용하고,
   아니라면 실제 원격 기본 브랜치를 확인한 후 data/characters에
   Git Submodule을 추가합니다. 기존 경로가 있다면 충돌 여부를 먼저 확인합니다.
4. 게임은 data/characters/characters.json을 로컬 데이터로 읽도록
   구현하거나 기존 데이터 로딩 코드를 수정합니다.
   게임 실행 중 원격 JSON을 직접 다운로드하지 않습니다.
5. characters.json은 읽기 전용 원본으로 취급합니다.
   원본 데이터, 기존 id, 속성 코드 및 스키마를 임의 변경하지 않습니다.
   한글 표시는 애플리케이션의 표시 매핑을 사용합니다.
6. JSON 구문, 필수 필드, id 중복, aliases 타입, 속성 허용값,
   image 필드 금지 등 공용 README의 검증 규칙을 적용합니다.
   기존 게임 기능과 데이터 호환성이 유지되는지 확인합니다.
7. 배포 환경에서도 서브모듈이 초기화되어 로컬 데이터가
   빌드에 포함되도록 기존 빌드 설정을 확인하고 필요한 부분만 수정합니다.
8. 별도 자동 동기화 워크플로는 만들지 않습니다.
   다음에 데이터를 수동으로 갱신할 명령을 프로젝트 README에 안내합니다.
   - git submodule update --init --remote --checkout -- data/characters
   - 검증 및 테스트 후 git add data/characters
   - 변경된 서브모듈 참조 커밋 및 필요 시 게임 재빌드·배포

완료 조건:
- .gitmodules와 서브모듈 경로가 정상적으로 설정된다.
- 게임이 로컬 characters.json을 기준으로 정상 동작한다.
- 공용 저장소를 직접 수정하거나 푸시하지 않는다.
- 검증 및 테스트 결과, 변경 파일, 수동 갱신 방법을 요약한다.
- 기존 작업을 덮어쓰지 않고, 사용자 승인 없이 커밋하거나 푸시하지 않는다.
```

### 방법 2. Git Submodule과 GitHub Actions로 자동 동기화

방법 1과 같은 서브모듈 구조를 사용하되, 팬게임 저장소에 GitHub Actions 워크플로를 추가합니다. 공용 데이터 저장소 자체에는 추가 설정이 필요하지 않습니다.

자동 동기화의 권장 흐름은 다음과 같습니다.

1. 일정 주기(예: 하루 한 번) 또는 수동 실행으로 워크플로를 시작합니다.
2. 팬게임의 기본 브랜치와 서브모듈을 체크아웃합니다.
3. 공용 데이터 저장소의 지정된 원격 브랜치에서 최신 커밋을 확인합니다.
4. 서브모듈을 최신 커밋으로 갱신하고 변경 여부를 검사합니다.
5. 변경이 있으면 JSON 스키마, 속성값 및 게임 호환성을 검증합니다.
6. 모든 검증과 테스트를 통과하면 팬게임 저장소의 서브모듈 참조만 갱신하여 커밋합니다. 보호 브랜치에 직접 푸시할 수 없는 경우에는 승인된 PR 방식으로 처리합니다.
7. 자동 배포가 필요한 경우 현재 프로젝트의 배포 구조에 맞게 검증된 변경사항을 빌드하고 배포합니다.

변경이 없으면 커밋이나 배포를 하지 않습니다. 검증에 실패하면 새 버전을 적용하지 않고 기존에 배포된 버전을 유지합니다.

`GITHUB_TOKEN`으로 푸시한 커밋은 일반적인 `push` 이벤트 기반의 후속 워크플로를 자동 실행하지 않습니다. 따라서 자동 재배포까지 원한다면 기존 배포 작업을 같은 워크플로에 연결하거나, 필요한 권한으로 명시적인 워크플로 호출을 구성해야 합니다. 브랜치 보호 설정 또는 배포 승인 절차를 우회해서는 안 됩니다.

GitHub Actions의 정기 실행은 즉각적인 업데이트를 보장하지 않으므로, 수동 실행도 함께 제공하는 것을 권장합니다.

#### AI 코딩 프롬프트 — Git Submodule + GitHub Actions

아래 프롬프트는 기존 AI 코딩 프롬프트에 추가하거나 단독으로 사용할 수 있습니다.

```text
캐릭터 데이터 저장소:
https://github.com/boldle-mybol/trickcal-kr-apostles

이 저장소의 characters.json을 내 애플리케이션의 공용 캐릭터 데이터로
사용하고, Git Submodule과 GitHub Actions를 이용해 자동 동기화까지
구현해 주세요.

[Git Submodule 연동]
1. 현재 프로젝트의 Git 상태, 파일 구조, 데이터 로딩 코드,
   기본 브랜치 및 기존 CI/CD 설정을 먼저 확인합니다.
2. 공용 저장소의 README.md와 characters.json을 읽고 데이터 규칙을 따릅니다.
3. 동일한 서브모듈이 있으면 재사용하고, 없다면 공용 저장소의 실제
   기본 브랜치를 확인한 후 data/characters에 Git Submodule을 추가합니다.
   기존 폴더와 충돌하는 경우 먼저 확인합니다.
4. 게임은 data/characters/characters.json을 로컬 파일로 사용합니다.
   원본 데이터 저장소에 푸시하거나 데이터를 임의로 수정하지 않습니다.
   기존 id, 속성 코드, 필수 필드 및 표시 매핑을 유지합니다.
5. 게임의 기존 빌드에서 서브모듈 초기화 및 로컬 JSON 포함을 보장합니다.

[GitHub Actions 자동 동기화]
6. 팬게임 저장소에 .github/workflows/sync-characters.yml을 추가하거나,
   기존 워크플로 구조에 적합하게 통합합니다.
7. 기본값으로 하루 한 번 정기 실행(schedule) 및
   Actions 탭에서 수동 실행(workflow_dispatch)을 지원합니다.
8. 팬게임의 기본 브랜치를 체크아웃하고 서브모듈을 초기화합니다.
   actions/checkout을 사용하는 경우 서브모듈 체크아웃을 활성화합니다.
9. 지정된 캐릭터 데이터 서브모듈만 다음 명령으로 갱신합니다.
   git submodule update --init --remote --checkout -- data/characters
10. 기존 커밋과 최신 커밋을 비교합니다. 변경 사항이 없으면
    커밋·푸시·배포 없이 정상 종료합니다.
11. 변경 사항이 있으면 JSON 구문, 필수 필드, id 중복, aliases 타입,
    속성 허용값 및 image 필드 금지를 검사합니다.
    프로젝트에서 사용하는 사도 id 등의 호환성 및 기존 게임 테스트와
    빌드도 검증합니다. 검증 실패 시 커밋하거나 배포하지 않습니다.
12. 검증에 성공한 경우에만 서브모듈 참조를 자동 커밋하도록 구성합니다.
    관련 없는 파일은 커밋하지 않습니다.
    자동 반영에 필요한 최소 권한만 부여하고, 보호 브랜치에서는
    기존 승인 정책에 맞는 PR 방식으로 처리합니다.
    강제 푸시 또는 브랜치 보호 우회는 하지 않습니다.
13. 동기화 작업이 중복 실행되지 않도록 동시 실행을 제어합니다.
    원격 변경과 충돌하면 기존 상태를 덮어쓰지 않고 실패 원인을 기록합니다.

[빌드 및 배포]
14. 프로젝트가 자동 배포를 사용한다면 데이터 업데이트 후 기존 배포
    방식으로 재빌드·재배포할 수 있도록 구성합니다.
    GITHUB_TOKEN을 사용한 자동 푸시가 일반적인 push 워크플로를
    다시 실행하지 않는다는 점을 고려하여, 같은 워크플로에
    배포를 연결하거나 적절한 명시적 호출 방식을 사용합니다.
    배포 승인 규칙 및 환경을 유지합니다.
15. 별도 자동 배포 환경이 없다면 임의로 새 배포 채널을 만들지 않고,
    동기화 이후 수동 빌드·배포가 필요하다는 점을 안내합니다.

완료 조건:
- 데이터가 정상적으로 서브모듈에 연결되고 게임에서 사용된다.
- 수동 및 정기 자동 동기화가 설정된다.
- 새 데이터가 없으면 불필요한 커밋이 생성되지 않는다.
- 잘못된 데이터가 자동으로 반영되지 않는다.
- 공용 저장소 자체는 수정하지 않는다.
- 기존 게임 기능과 배포 절차를 유지한다.
- 변경 파일, 실행한 검증, 권한 및 배포 설정, 수동 실행 방법을 설명한다.
- 실제 커밋이나 푸시는 사용자 승인 후에만 수행한다.
  승인된 자동화 워크플로는 설정된 권한과 정책 안에서 동작한다.
```

위 프롬프트는 동기화 방법을 선택하기 위한 추가 지침입니다. 앞서 제공된 AI 코딩 프롬프트 및 데이터 수정 규칙은 그대로 사용할 수 있습니다.
