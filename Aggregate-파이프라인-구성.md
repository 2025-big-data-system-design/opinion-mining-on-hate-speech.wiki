## 🛠️ Aggregate 파이프라인 구성

### 🔹 get_offensive_pipeline

#### 📌 match_offensive_with_group

- **역할:**  
  `OFF == True`이며, `GRP`(공격 대상 그룹)이 존재하는 문서만 필터링

- **MongoDB Stage 코드:**
  ```json
  {
    "$match": {
      "OFF": true,
      "GRP": { "$ne": null }
    }
  }
  ```

- **설명:**  
  공격성 댓글 중에서, 공격 대상이 명시된 문서만 분석 대상으로 선택  
  (예: 타겟 그룹이 없는 단순 악성 댓글은 분석에서 제외됨)

- **실행 결과 예시:**  
  `OFF: true`이며 `GRP` 값이 존재하는 문서만 파이프라인의 다음 단계로 전달됨

---

#### 📌 project_basic_fields

- **역할:**  
  분석에 필요한 최소한의 필드만 추출

- **MongoDB Stage 코드:**
  ```json
  {
    "$project": {
      "news_title": "$title",
      "comment_text": "$comment",
      "target_type": "$TGT",
      "target_group": "$GRP",
      "offensive_phrase": "$OFF_span",
      "date": "$date",
      "_id": 0
    }
  }
  ```

- **설명:**  
  시각화와 분석에 필요한 필드만 선별하여 반환  
  불필요한 내부 ID나 기타 메타데이터는 제외

- **실행 결과 예시:**  
  각 문서는 다음과 같은 구조로 정제됨:
  ```json
  {
    "news_title": "...",
    "comment_text": "...",
    "target_type": "group",
    "target_group": "gender-female",
    "offensive_phrase": "...",
    "date": "2022-06-14"
  }
  ```


---

### 🔹 get_gender_year_pipeline  
#### 📌 match_offensive_with_group  
-  
#### 📌 project_basic_fields  
-  
#### 📌 match_gender_group  
-  
#### 📌 extract_gender_field  
-  
#### 📌 extract_gender_and_year  
-  
#### 📌 group_by_gender_year  
-  
#### 📌 project_gender_year_count  
-  

---

### 🔹 get_politics_year_pipeline  
#### 📌 match_offensive_with_group  
-  
#### 📌 project_basic_fields  
-  
#### 📌 match_politics_group  
-  
#### 📌 extract_politics_field  
-  
#### 📌 extract_politics_and_year  
-  
#### 📌 group_by_politics_year  
-  
#### 📌 project_politics_year_count  
-  

---

### 🔹 get_race_year_pipeline  
#### 📌 match_offensive_with_group  
-  
#### 📌 project_basic_fields  
-  
#### 📌 match_race_group  
-  
#### 📌 extract_race_field  
-  
#### 📌 explode_race  
-  
#### 📌 extract_race_and_year  
-  
#### 📌 group_by_race_year  
-  
#### 📌 project_race_year_count  
-  
