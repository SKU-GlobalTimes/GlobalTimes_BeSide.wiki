# Lazy Loading & 프록시 객체

## Lazy Loading이란?

JPA에서 연관관계 엔티티를 **실제로 접근하는 시점**에 DB에서 조회하는 방식.

```java
@ManyToOne(fetch = FetchType.LAZY)
private Source source;  // 조회 시 실제 Source 데이터를 가져오지 않음
```

반대 개념은 `FetchType.EAGER` - 항상 즉시 JOIN해서 함께 가져옴.

---

## 프록시 객체란?

Lazy Loading을 구현하기 위해 Hibernate가 만드는 **가짜 객체**.

```
Article 조회 시:
    article.source → 실제 Source 객체가 아닌 Source$HibernateProxy 객체 주입
    article.source.getSourceName() 호출 시 → 그 시점에 SELECT * FROM source WHERE id = ?
```

즉, 실제 데이터는 **getter를 호출하는 순간** DB에서 가져온다.

---

## LazyInitializationException 발생 조건

프록시 객체에 접근할 때 **JPA 세션(영속성 컨텍스트)이 닫혀 있으면** 발생.

```
JPA 세션 범위 밖에서 getter 호출
    → Hibernate가 DB 조회를 시도
    → 세션이 없어서 연결 불가
    → LazyInitializationException
```

---

## 실제 발생 케이스 (이 프로젝트)

`spring.jpa.open-in-view=false` 설정 이후, 검색 API에서 에러 발생.

```
GET /api/search?text=트럼프

SearchController.getSearchArticles()
    → articleRepository.searchByDescriptionOrTitle()  ← 여기서 세션 열리고 닫힘
    → SearchArticlesService에서 article.getSource().getSourceName() 접근
    → Source는 LAZY → 프록시 객체 → 세션 없음 → 터짐
```

```
ERROR: LazyInitializationException
could not initialize proxy [Source#412] - no Session
at SearchArticlesService.getSearchArticles(SearchArticlesService.java:33)
```

---

## 해결 방법

`@Transactional(readOnly = true)` 추가로 메서드 전체 실행 동안 세션 유지.

```java
// 수정 전 - 세션이 레포지토리 호출 후 바로 닫힘
public SearchResDTO getSearchArticles(String text, String translatedText) { ... }

// 수정 후 - 메서드 종료까지 세션 유지
@Transactional(readOnly = true)
public SearchResDTO getSearchArticles(String text, String translatedText) { ... }
```

`readOnly = true` 는 읽기 전용 트랜잭션으로, 불필요한 dirty checking(변경 감지)을 생략해 성능상 이점이 있음.

---

## open-in-view와의 관계

| 설정 | 세션 범위 | 문제 |
|---|---|---|
| `open-in-view=true` (기본값) | HTTP 요청 전체 | 뷰 렌더링까지 DB 커넥션 점유 |
| `open-in-view=false` (권장) | 트랜잭션 범위 | 서비스에 @Transactional 명시 필요 |

`open-in-view=false`로 설정하면 커넥션 낭비는 없어지지만,  
**서비스 레이어에서 Lazy 관계에 접근하는 모든 메서드에 `@Transactional`을 명시해야 한다.**

---

## 요약

> Lazy Loading은 성능 최적화를 위한 지연 조회 전략이지만,  
> JPA 세션 범위 밖에서 접근하면 LazyInitializationException이 발생한다.  
> `open-in-view=false` 환경에서는 서비스 메서드에 `@Transactional`을 명시해 세션 범위를 보장해야 한다.