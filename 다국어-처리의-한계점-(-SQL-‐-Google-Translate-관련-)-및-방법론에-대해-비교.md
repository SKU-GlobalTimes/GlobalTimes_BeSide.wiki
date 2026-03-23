## 배경
GlobalTimes BeSide는 각국 언어로 된 기사를 수집한다.  
사용자가 검색어를 입력할 때, DB에 저장된 다국어 기사를 어떻게 탐색할 것인가의 문제가 발생한다.
---
## 현재 구조
```
사용자 입력 "기술"
    → Google Translate API → "technology" (영어 번역)
    → DB 검색 (title, description 대상)
    → 영어 기사만 완전 탐색 가능
    → 일본어/한국어/아랍어 기사는 탐색 불가
```
---
## 방법론 비교
### 방법 1. 현재 방식 - LIKE + 단방향 번역
```sql
WHERE LOWER(title) LIKE LOWER(CONCAT('%', :translatedText, '%'))
```
| 항목 | 내용 |
|---|---|
| 비용 | 검색 1회당 Google Translate 1회 호출 |
| 탐색 대상 | 영어 기사 위주 |
| 성능 | Full Table Scan (인덱스 미사용) |
| 다국어 커버리지 | 낮음 |
---
### 방법 2. title_en 컬럼 추가 - 수집 시 번역 저장
기사 수집 시점에 title을 영어로 번역해서 `title_en` 컬럼에 저장.  
검색은 `title_en` 기준으로만 수행.
```sql
WHERE title_en LIKE '%technology%'
```
| 항목 | 내용 |
|---|---|
| 비용 | 기사 저장 1건당 Google Translate 1회 호출 (누적 과금) |
| 탐색 대상 | 모든 언어 기사 (영어로 변환 저장되므로) |
| 성능 | LIKE이므로 여전히 Full Table Scan |
| 다국어 커버리지 | 높음 (영어 기준 통합 탐색) |
| 단점 | 기사 수만큼 번역 API 호출 → 학생 프로젝트엔 비용 부담 |
---
### 방법 3. MySQL Full-Text Search (현재 적용)
```sql
WHERE MATCH(title, description) AGAINST(:translatedText IN BOOLEAN MODE)
```
| 항목 | 내용 |
|---|---|
| 비용 | 검색 1회당 Google Translate 1회 호출 (방법 1과 동일) |
| 탐색 대상 | 영어 기사 위주 (번역 방향이 영어 단방향이므로) |
| 성능 | FULLTEXT 역색인 인덱스 사용 → Full Table Scan 제거 |
| 다국어 커버리지 | 낮음 (방법 1과 동일) |
| 개선점 | 성능은 개선, 다국어 커버리지는 미개선 |
---
### 방법 4. Elasticsearch (장기 목표)
별도 검색 엔진 서버를 운영. 다국어 형태소 분석기(nori, kuromoji 등) 내장.
| 항목 | 내용 |
|---|---|
| 비용 | 서버 운영 비용 (자체 호스팅 시 무료, 클라우드 시 과금) |
| 탐색 대상 | 전 언어 기사 완전 탐색 가능 |
| 성능 | 수백만 건도 빠른 탐색 |
| 다국어 커버리지 | 높음 (언어별 토크나이저 적용 시) |
| 단점 | 구현 난이도 높음, 인프라 추가 필요 |
---
## 결론 및 현재 한계
| 방법 | 성능 개선 | 다국어 커버리지 | 비용 |
|---|---|---|---|
| LIKE + 번역 | ❌ | ❌ | 낮음 |
| title_en 저장 | ❌ | ✅ | 높음 (누적) |
| Full-Text Search | ✅ | ❌ | 낮음 |
| Elasticsearch | ✅ | ✅ | 중간~높음 |
현재 프로젝트는 **방법 3 (Full-Text Search)** 적용.  
성능은 개선되었으나, 비영어 기사(한국어/일본어/아랍어 등)는  
해당 언어로 직접 검색 시에만 탐색되는 한계가 존재한다.
> **추후 계획**: Elasticsearch 도입 시 언어별 형태소 분석기 적용으로 완전한 다국어 통합 검색 구현 예정.
