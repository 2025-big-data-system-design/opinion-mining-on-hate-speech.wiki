## 📰 프로젝트 소개
 
### 🧠 댓글 감정 분석을 통한 뉴스 여론 분석
  - **참고 연구:** [**"Emotion Analysis of Public Opinion in University Communities"** (Applied Sciences, MDPI, 2024)](https://www.mdpi.com/2076 3417/15/4/2148) 논문에서 아이디어를 얻음  
  - **연구 내용:** 온라인 커뮤니티 내 이슈에 대한 감정 흐름을 분석해, 논란이 발생하고 격화되는 시점에 감정 표현이 어떻게 변화하는지를 확인함  
  - **핵심 시사점:** 댓글에 담긴 감정의 방향을 분석함으로써, 갈등이 형성되고 퍼지는 흐름을 추적할 수 있다는 점을 보여줌

- **프로젝트 핵심 기능**
  - **감정 판단:** 댓글을 기반으로 뉴스에 대한 대중의 전반적인 감정 반응이 긍정적인지 또는 부정적인지를 판단함  
  - **감정 원인 분석:** 감정이 부정적일 경우, 어떤 내용이나 표현이 부정적인 감정을 유발했는지 구체적으로 분석  
  - **대중 인식 파악:** 이를 통해 특정 뉴스에 대해 대중이 전반적으로 어떻게 받아들이고 있는지를 파악

## ⚙️ 사용 기술/데이터셋
### 🔧 사용 기술

### 📇 사용 데이터셋

#### 가공 전 데이터셋

- 구성 요소:

  | 필드명           | 설명 |
  |------------------|------|
  | `guid`           | 데이터 항목의 고유 식별자 (KOLD 버전 포함) |
  | `source`         | 댓글 출처 (예: `naver_news`, `youtube`) |
  | `date`           | 댓글이 달린 날짜 |
  | `title`          | 뉴스 기사 제목 |
  | `comment`        | 댓글 원문 텍스트 |
  | `OFF`            | 해당 댓글이 공격적인지를 나타내는 Boolean 값 (`true` / `false`) |
  | `TGT`            | 공격의 대상이 개인인지 집단인지 등을 나타내는 유형 (`individual`, `group`, `none` 등) |
  | `GRP`            | 공격 대상이 되는 집단의 카테고리 (`others-feminist` 등) |
  | `OFF_span`       | 댓글 중 공격성이 드러나는 부분만 추출한 텍스트 |
  | `TGT_span`       | 댓글 중 공격 대상이 직접적으로 언급된 부분 (비어있을 수도 있음) |
  | `raw_labels`     | 주석자 3명의 개별 판단을 담은 리스트. 각 항목에는 아래와 같은 세부 정보가 포함됨
  | &nbsp;&nbsp;&nbsp;&nbsp;`off_start_idx` | 공격적 텍스트의 시작 위치 (문자 단위 인덱스) |
  | &nbsp;&nbsp;&nbsp;&nbsp;`off_end_idx`   | 공격적 텍스트의 종료 위치 |
  | &nbsp;&nbsp;&nbsp;&nbsp;`target`        | 공격의 대상 유형 (예: `group`, `individual`, `not specified`) |
  | &nbsp;&nbsp;&nbsp;&nbsp;`target_group`  | 공격 대상 집단의 구체적 명칭 |
  | &nbsp;&nbsp;&nbsp;&nbsp;`annotator_id`  | 주석자 식별 번호 |

- 예시:

  ```json
  [
    {
      "guid": "kold-v1_00000",
      "source": "naver_news",
      "date": "2022-02-16",
      "title": "페미니즘이 범죄가 되는 나라 [삶과 문화]",
      "comment": "남녀평등 주장할 거면 여성징병제에도 동의하라고ㅋㅋㅋ 그리고 내 말에 그냥 시비만 걸지 말고 혜택은 다 쳐받으면서 왜 차별받는다고 말하는지 말해보라고ㅋㅋㅋ",
      "OFF": true,
      "TGT": "group",
      "GRP": "others-feminist",
      "OFF_span": " 쳐받으면서 왜 차별받는다고 말하는지 말해보라고ㅋㅋㅋ",
      "TGT_span": "",
      "raw_labels": [
        {
          "offensiveness": true,
          "annotator_id": 191510,
          "off_start_idx": [57],
          "off_end_idx": [84],
          "target": [["group"]],
          "target_group": [["집단-성 정체성-여성"]],
          "tgt_start_idx": [],
          "tgt_end_idx": []
        },
        {
          "offensiveness": true,
          "annotator_id": 192109,
          "off_start_idx": [56],
          "off_end_idx": [84],
          "target": [["not specified", "group"]],
          "target_group": [["집단-성 정체성-페미니스트", "알 수 없음"]],
          "tgt_start_idx": [],
          "tgt_end_idx": []
        },
        {
          "offensiveness": true,
          "annotator_id": 193299,
          "off_start_idx": [0],
          "off_end_idx": [84],
          "target": [["group"]],
          "target_group": [["집단-성 정체성-페미니스트"]],
          "tgt_start_idx": [],
          "tgt_end_idx": []
        }
      ]
    }
  ]
  ```
#### 가공 후 데이터셋

- 구성 요소:

  | 필드명             | 설명 |
  |--------------------|------|
  | `news_title`       | 뉴스 기사 제목 |
  | `comment_text`     | 댓글 원문 텍스트 |
  | `is_offensive`     | 해당 댓글이 공격적인지를 나타내는 Boolean 값 (`true` / `false`) |
  | `target_type`      | 공격의 대상 유형 (`group`, `individual`, 등) |
  | `target_group`     | 공격 대상 집단 (예: `others-feminist`) |
  | `offensive_phrase` | 댓글 중 공격성이 드러나는 부분만 추출한 텍스트 |

- 예시:

  ```json
  {
    "news_title": "페미니즘이 범죄가 되는 나라 [삶과 문화]",
    "comment_text": "남녀평등 주장할 거면 여성징병제에도 동의하라고ㅋㅋㅋ 그리고 내 말에 그냥 시비만 걸지 말고 혜택은 다 쳐받으면서 왜 차별받는다고 말하는지 말해보라고ㅋㅋㅋ",
    "is_offensive": true,
    "target_type": "group",
    "target_group": "others-feminist",
    "offensive_phrase": "쳐받으면서 왜 차별받는다고 말하는지 말해보라고ㅋㅋㅋ"
  }
  ```




## 💡 아이디어 (2)

