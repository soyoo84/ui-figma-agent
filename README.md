# 🎨 AS-IS to TO-BE Figma UI 변환 워크플로우

본 문서는 기존 AS-IS 웹 화면을 Figma로 추출하고, 사내 TO-BE 표준 컴포넌트 라이브러리 및 디자인 시스템을 적용하여 화면을 재구성하는 작업 가이드입니다. 

## 📋 사전 준비 (Prerequisites)
- **Figma 플러그인**: 
  - `html.to.design` (AS-IS 화면을 Figma로 추출)
  - `Similayer` (동일 속성의 레이어 일괄 선택용)
- **디자인 라이브러리**: TO-BE 에셋 및 컴포넌트 라이브러리가 Figma 팀 라이브러리(Team Library)에서 활성화(ON) 상태여야 합니다.
- **타겟 환경**: 추출할 AS-IS 화면을 브라우저에 렌더링할 수 있는 로컬 환경(`localhost`) 또는 개발/운영 서버 URL이 필요합니다.

## 🗺️ 워크플로우 한눈에 보기 (Workflow Overview)

```mermaid
flowchart TD
    A["AS-IS 웹 화면 준비<br>(Browser)"] --> B("html.to.design 확장 캡처")
    B --> C["Figma로 가져오기<br>(.h2d Import)"]

    subgraph "UI 변환 작업 (Figma)"
        C --> D["색상 및 텍스트 매핑<br>(Selection Colors / Similayer)"]
        D --> E["컴포넌트 스왑<br>(Paste to Replace)"]
        E --> F["구조 정리 및 오토 레이아웃<br>(Shift + A)"]
        F --> G["에셋 및 아이콘 정리<br>(Mask 해제 / Replace)"]
    end

    subgraph "UI 정의서 문서화 (Figma Native)"
        G -.-> H["컴포넌트 Description 기재"]
        G -.-> I["Dev Mode Annotation 작성"]
        G -.-> J["EightShapes Specs 렌더링"]
    end

    H & I & J --> K((("TO-BE 화면 완성<br>및 Handoff")))
    K --> L[("사내 위키 연동")]
```

---

## � 작업 절차 (Workflow)

### 1. AS-IS 화면 추출 (Raw Data)
AS-IS 환경(특히 로그인이나 로컬 개발 환경)을 가장 정확하게 캡처하기 위해 **Chrome 확장 프로그램** 방식을 권장합니다.

1. **Chrome 확장 프로그램 설치**: 크롬 웹스토어에서 `html.to.design` 확장 프로그램을 설치합니다.
2. **AS-IS 화면 준비**: 브라우저에서 추출할 프로젝트 화면을 실행하고 캡처할 상태(로그인 완료, 모달 창 오픈, 탭 활성화 등)를 화면에 띄워둡니다.
3. **화면 추출 (.h2d)**: 우측 상단의 Chrome 확장 프로그램 아이콘을 클릭하고 캡처 범위(`Full page`, `Viewport`, `Selection`)를 선택하여 `.h2d` 확장자 파일을 다운로드합니다.
4. **Figma로 가져오기**: 
   - Figma 파일의 빈 캔버스에서 우클릭 -> `Plugins` -> `html.to.design`을 클릭하거나, 상단 툴바의 **Resources(단축키 `Shift + I`)** 메뉴에서 플러그인을 검색하여 실행합니다.
   - 플러그인 창의 `Import via Chrome extension` 영역에 다운로드한 `.h2d` 파일을 드래그 앤 드롭합니다.
5. **결과 확인 및 폰트 매핑**: 화면 렌더링이 끝나면, Missing Fonts(누락된 폰트) 알림이 뜰 수 있습니다. 이때 사내 표준 폰트로 일괄 대체(Replace)를 진행합니다.

*⚠️ 주의: 추출된 데이터는 실제 코드가 렌더링된 DOM 요소들을 기반으로 생성된 그룹, 오토 레이아웃, 텍스트 레이어의 조합이며 TO-BE 컴포넌트와는 연결되어 있지 않습니다.*

### 2. 색상 및 텍스트 스타일 일괄 매핑
1. 추출된 전체 프레임을 선택한 후, 우측 패널 하단의 **Selection Colors**를 확인합니다.
2. 하드코딩된 Hex 색상 값(예: `#FFFFFF`, `#333333`)을 TO-BE 디자인 시스템의 Variable / Color Style로 일괄 연결합니다.
3. **텍스트 폰트/스타일 일괄 매핑 (추천 도구 활용)**:
   - **Missing Fonts (Figma 기본 기능)**: 우측 상단의 `?` 아이콘(누락된 폰트)을 클릭하여 웹 폰트를 사내 표준 폰트로 일괄 대체합니다.
   - **Font Replacer (플러그인)**: 단축키 `Shift + I`를 눌러 **Plugins** 탭에서 'Font Replacer'를 검색 및 실행한 뒤, 화면 내 특정 폰트를 지정해 TO-BE 폰트로 일괄 치환(Replace)합니다.
   - **Similayer (플러그인)**: 기준 텍스트 레이어를 선택하고 `Shift + I`로 'Similayer'를 실행합니다. 플러그인 창에서 동일하게 맞출 속성(예: Font size)을 체크하고 'Select All'을 누른 뒤, TO-BE 스타일을 일괄 적용합니다.

### 3. 컴포넌트 스왑 (Paste to Replace) ⭐️
기존의 단순 그룹 레이어들을 표준 컴포넌트로 가장 빠르게 교체하는 핵심 단계입니다.
1. **Assets** 패널에서 TO-BE 컴포넌트(표준 버튼, 인풋 박스 등)를 캔버스로 꺼낸 뒤 복사(`Cmd/Ctrl + C`)합니다.
2. 교체할 AS-IS 화면 내의 요소들을 선택합니다.
   - *Tip: 기준 요소를 하나 선택하고 `Shift + I`로 `Similayer`를 실행하면, 폰트 크기나 색상이 동일한 요소들을 한 번에 다중 선택할 수 있습니다.*
3. 단축키 **`Cmd/Ctrl + Shift + R` (Paste to Replace)**를 입력하여 동일한 위치에 컴포넌트로 즉시 교체합니다.

**🔥 [Tip] 테이블 및 리스트 형태의 반복 UI 교체 노하우**
- 플러그인으로 추출한 테이블/리스트는 HTML 태그 구조로 인해 프레임 깊이(Depth)가 깊고 복잡합니다.
- 개별 셀(Cell)이나 텍스트 단위로 교체하지 말고, **행(Row) 단위로 프레임을 다중 선택하여 TO-BE Row 컴포넌트로 일괄 스왑**하는 것이 빠릅니다.
- 또는 기존 데이터만 참고하고 **추출된 그룹을 삭제한 뒤, TO-BE 컴포넌트를 새로 배치(Delete & Rebuild)**하는 방식이 구조를 가장 깔끔하게 유지할 수 있습니다. 
- 빈 테이블에 데이터를 채울 때는 `Content Reel`이나 `Google Sheets Sync` 플러그인을 활용하세요.

#### 💡 Content Reel 플러그인 상세 사용법 (더미 데이터 일괄 삽입)
1. **대상 레이어 다중 선택**: 테이블 컴포넌트 내에서 동일한 유형의 데이터가 들어갈 텍스트 레이어(예: '이름' 열에 해당하는 텍스트들)를 모두 선택합니다. (`Similayer` 플러그인 또는 `Shift + Click` 활용)
2. **플러그인 실행**: 단축키 `Shift + I`를 누르고 **Plugins** 탭에서 `Content Reel`을 검색하여 실행합니다.
3. **텍스트 데이터 채우기**: 
   - 플러그인의 `Text` 탭에서 원하는 데이터 종류(예: Full Name, Email, Date, Phone 등)를 찾아 클릭합니다.
   - 선택해 둔 텍스트 레이어들에 각기 다른 랜덤 데이터가 일괄적으로 삽입됩니다.
4. **이미지/아바타 채우기**: 프로필 사진이 들어갈 도형(원형 등)들을 다중 선택한 뒤, `Images` 탭에서 'Avatars'를 클릭하면 다양한 인물 사진이 한 번에 채워집니다.
5. **커스텀 데이터 등록**: 사내 도메인에 맞는 특화된 데이터(예: 사내 특정 상품명, 부서명 목록)가 필요하다면, 본인 계정으로 로그인 후 `Add`를 눌러 나만의 텍스트 데이터셋을 만들어 팀원들과 공유할 수 있습니다.

### 4. 오토 레이아웃(Auto Layout) 적용 및 구조 정리
1. 컴포넌트 교체가 완료되면, 기존에 플러그인이 생성한 복잡한 프레임 그룹을 해제(`Cmd/Ctrl + Shift + G`)합니다.
2. 교체된 TO-BE 컴포넌트들을 묶어 새롭게 **오토 레이아웃(`Shift + A`)**을 적용합니다.
3. TO-BE UI 가이드라인에 맞춰 여백(Padding)과 간격(Gap) 수치를 조정합니다.

### 5. 에셋 및 아이콘 정리
플러그인으로 추출 시 SVG 아이콘이나 이미지가 불필요한 마스크(Mask)로 덮여 있거나 깨지는 현상이 자주 발생합니다.

- **아이콘 일괄 교체 (권장)**: 깨진 마스크를 일일이 수정하지 마세요. `Similayer` 플러그인으로 동일한 크기(예: 24x24)의 깨진 아이콘 프레임을 모두 선택한 후, TO-BE 아이콘 컴포넌트로 `Paste to Replace` 하는 것이 가장 확실합니다.
- **마스크/클립 해제**: 마스크 때문에 이미지가 안 보인다면 레이어 선택 후 `Cmd/Ctrl + Control + M` (Use as Mask 토글)을 눌러 마스크를 해제하거나, 프레임의 `Clip content` 체크를 해제합니다.
- **벡터 병합 (Flatten)**: 쪼개진 벡터 도형을 그대로 써야 한다면 다중 선택 후 `Cmd/Ctrl + E` (Flatten)를 눌러 하나의 깔끔한 벡터 레이어로 합칠 수 있습니다.

## 💡 유용한 단축키 모음

| 기능 | Mac | Windows |
| --- | --- | --- |
| **선택하여 교체하기** | `Cmd + Shift + R` | `Ctrl + Shift + R` |
| **오토 레이아웃 추가** | `Shift + A` | `Shift + A` |
| **그룹/프레임 해제** | `Cmd + Shift + G` | `Ctrl + Shift + G` |
| **컴포넌트화 하기** | `Cmd + Option + K` | `Ctrl + Alt + K` |
| **마스크 설정/해제** | `Cmd + Ctrl + M` | `Ctrl + Alt + M` |
| **벡터 병합(Flatten)** | `Cmd + E` | `Ctrl + E` |
| **플러그인/리소스 검색** | `Shift + I` | `Shift + I` |

---

## 🏷️ 컴포넌트 및 레이어 네이밍 규칙 (Naming Convention)

Figma에서 에셋을 체계적으로 관리하고, 개발 코드와의 원활한 동기화(Handoff)를 위해 아래의 네이밍 규칙을 준수합니다.

### 1. 슬래시(/)를 활용한 계층 구조화
이름에 슬래시(`/`)를 포함하면 Figma의 Assets 패널과 컴포넌트 속성에서 자동으로 폴더 구조로 분류됩니다.
- **기본 포맷**: `Category / Component / Variant / State`
- **예시**: 
  - `Button / Primary / Large / Default`
  - `Icon / Navigation / Home`

### 2. 명확한 레이어 네이밍
자동으로 생성된 `Frame 1234` 같은 이름은 방치하지 않고 역할을 명확히 기재합니다. (예: `Header`, `Table-Row`, `Input-Group`)

### 3. 영문 사용 및 케이스(Case) 통일
추후 디자인 토큰(Design Token) 및 코드 자동화 파이프라인 연동을 고려하여, 가급적 **영문**을 사용하고 `PascalCase` 또는 `kebab-case`로 팀 컨벤션을 통일합니다.

---

## 📝 UI 정의서(화면 설계서) 작성 워크플로우 (Figma 기능 중심)

AS-IS 화면을 TO-BE 표준으로 변환한 후, Figma의 내장 기능 및 생태계를 최대한 활용하여 UI 정의서(화면 설계서)를 작성하고 반자동화하는 절차입니다. 외부 문서 도구(Word, PPT 등) 의존도를 낮추고 Figma를 Single Source of Truth로 활용합니다.

### 1. 컴포넌트 Description 및 속성(Properties) 명세 (Figma Native)
- **방법**: TO-BE 마스터 컴포넌트(Main Component) 설정 패널에서 `Description` 란에 해당 컴포넌트의 목적, 상태(State), 유효성 검사(Validation) 정책을 텍스트로 미리 기재합니다.
- **효과**: 작성된 내용은 화면 설계서 역할을 하며, **Dev Mode**에서 개발자가 요소를 클릭(Inspect)할 때 자동으로 노출되어 별도의 문서 없이 정책 확인이 가능합니다.

### 2. Dev Mode Annotation (주석 기능) 활용
- **방법**: Figma Dev Mode에 내장된 **Annotation(주석)** 도구를 사용하여, 디자인 화면 위에 인터랙션 규칙, 예외 처리, 비즈니스 로직 등을 직접 마크업합니다.
- **효과**: 화면 디자인과 정책 텍스트가 한곳에 결합되어 정책 변경 시 문서와 디자인의 싱크가 어긋나는 문제를 방지합니다.
- **🎨 Annotation 색상 컨벤션 (권장)**:
  - 🔵 **Blue (인터랙션)**: 화면 이동, 클릭 액션, 모달/팝업 등 UI 동작
  - 🔴 **Red (예외/오류)**: 유효성 검사 규칙, 에러 메시지 노출, 비활성화(Disabled) 조건
  - 🟡 **Yellow (비즈니스 로직)**: 데이터 노출/정렬 기준, 일반 정책 및 기획 의도
  - 🟢 **Green (API/데이터)**: 연동 API 정보, 성공 상태 처리, 데이터 포맷 (개발 참고용)

### 3. 명세 자동화 플러그인 (EightShapes Specs 등) 적용
- **방법**: 문서화할 프레임이나 컴포넌트를 선택한 후, 단축키 `Shift + I`를 통해 `EightShapes Specs` 또는 `Measure` 플러그인을 검색 및 실행하여 Spec Sheet를 캔버스 빈 공간에 자동으로 렌더링합니다.
- **효과**: 간격(Spacing), 폰트 스타일, 컴포넌트 해부도, 변수(Variables) 정보 등을 수작업 없이 시각적 문서 형태로 빠르게 뽑아낼 수 있습니다.

### 4. 사내 위키 및 협업 툴(Notion 등) 연동
- **방법**: Figma 캔버스에 **Notion, Confluence 등의 문서 도구 Widget**을 띄우거나 플러그인을 설치하여, 복잡한 비즈니스 정책 문서를 디자인 프레임 바로 옆에 연동(Link)합니다.
- **효과**: UI 적인 정의는 Figma Native 기능에 맡기고, 복잡한 정책은 사내 위키와 양방향 동기화하여 기획자와 개발자의 컨텍스트 스위칭을 줄입니다.
