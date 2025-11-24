#### 관리자 관련 기능/비즈니스 로직에 대한 서비스 리팩토링 정리입니다.

---

<details>
<summary><h1>1. 관리자 통계/메트릭 계산 로직 분리</h1></summary>

### 1-1. getAdminStats – 모든 계산이 한 메서드 안에 있던 구조 → 헬퍼로 분리

```java
// Before: getAdminStats 안에 오늘/주간 메트릭 + Profile 변환 로직이 모두 포함

public AdminStats getAdminStats() {
    long totalUsers = userRepository.count();
    long totalPosts = postRepository.count();
    LocalDate today = LocalDate.now();
    DailyMetricsEntity todayRow = dailyMetricsRepository.findById(today).orElse(null);
    long todayChats = todayRow != null ? todayRow.getChatCount() : 0L;
    // loginCount를 사용 (visitCount가 아닌)
    long todayVisits = todayRow != null ? todayRow.getLoginCount() : 0L;
    LocalDate start = today.minusDays(6);
    List<DailyMetricsEntity> recent = dailyMetricsRepository.findAllByStatDateBetween(start, today);
    long weekChats = recent.stream().mapToLong(DailyMetricsEntity::getChatCount).sum();
    long weekVisits = recent.stream().mapToLong(DailyMetricsEntity::getLoginCount).sum();
    List<Profile> users = userRepository.findAll()
        .stream()
        .map(u -> Profile.builder()
            .nickname(u.getNickname())
            .email(u.getEmail())
            .phoneNumber(u.getPhoneNumber())
            .gender(u.getGender())
            .age(u.getAge())
            .build()
        )
        .toList();
    return AdminStats.builder()
        .totalUsers(totalUsers)
        .totalPosts(totalPosts)
        .todayChats(todayChats)
        .todayVisits(todayVisits)
        .weekChats(weekChats)
        .weekVisits(weekVisits)
        .users(users)
        .build();
}
```


```java
// After: 오늘/주간 메트릭, 전체 사용자 Profile 변환을 각각 헬퍼로 분리

public AdminStats getAdminStats() {
    long totalUsers = userRepository.count();
    long totalPosts = postRepository.count();
    LocalDate today = LocalDate.now();

    DailyMetricPoint todayMetrics = loadTodayMetrics(today);
    WeeklyMetricPoint recentWeekMetrics = loadRecentWeekMetrics(today);
    List<Profile> users = loadAllProfiles();

    return AdminStats.builder()
        .totalUsers(totalUsers)
        .totalPosts(totalPosts)
        .todayChats(todayMetrics.getChatCount())
        .todayVisits(todayMetrics.getVisitCount())
        .weekChats(recentWeekMetrics.getChatCount())
        .weekVisits(recentWeekMetrics.getVisitCount())
        .users(users)
        .build();
}

// 헬퍼 예시(기존 로직을 메서드로 추출한 형태)

private DailyMetricPoint loadTodayMetrics(LocalDate date) {
    DailyMetricsEntity row = dailyMetricsRepository.findById(date).orElse(null);
    return DailyMetricPoint.builder()
        .date(date)
        .chatCount(row != null ? safe((long) row.getChatCount()) : 0L)
        .visitCount(row != null ? safe((long) row.getLoginCount()) : 0L)
        .build();
}

private WeeklyMetricPoint loadRecentWeekMetrics(LocalDate end) {
    LocalDate start = end.minusDays(6);
    List<DailyMetricsEntity> recent =
        dailyMetricsRepository.findAllByStatDateBetween(start, end);
    long weekChats = recent.stream().mapToLong(DailyMetricsEntity::getChatCount).sum();
    long weekVisits = recent.stream().mapToLong(DailyMetricsEntity::getLoginCount).sum();
    return WeeklyMetricPoint.builder()
        .chatCount(weekChats)
        .visitCount(weekVisits)
        .start(start)
        .end(end)
        .build();
}

private List<Profile> loadAllProfiles() {
    return userRepository.findAll().stream()
        .map(u -> Profile.builder()
            .nickname(u.getNickname())
            .email(u.getEmail())
            .phoneNumber(u.getPhoneNumber())
            .gender(u.getGender())
            .age(u.getAge())
            .build()
        )
        .toList();
}
```


**요지**

- 통계 계산/집계/DTO 변환이 한 메서드에 뒤섞여 있던 걸, “오늘 메트릭/주간 메트릭/전체 유저 목록”으로 책임을 쪼갠 형태다.[^2][^1]
- 이후 getTodayMetrics, getDailyRange, getWeeklyMetrics 도 같은 헬퍼(toDailyMetricPoint, groupByWeek, toWeeklyMetricPoint, sortWeeklyMetrics)를 재사용하게 되어, 메트릭 계산 규칙을 한 곳에서 관리할 수 있게 된다.[^3][^1]

***

### 1-2. getTodayMetrics / getDailyRange – 중복 로직 제거

```java
// Before: getAdminStats 와 유사한 계산 로직이 또 등장

public DailyMetricPoint getTodayMetrics() {
    LocalDate today = LocalDate.now();
    DailyMetricsEntity e = dailyMetricsRepository.findById(today).orElse(null);
    return DailyMetricPoint.builder()
        .date(today)
        .chatCount(e != null ? safe((long)e.getChatCount()) : 0)
        // getVisitCount() → getLoginCount()로 수정
        .visitCount(e != null ? safe((long)e.getLoginCount()) : 0)
        .build();
}

public List<DailyMetricPoint> getDailyRange(LocalDate start, LocalDate end) {
    return dailyMetricsRepository.findAllByStatDateBetween(start, end).stream()
        .map(e -> DailyMetricPoint.builder()
            .date(e.getStatDate())
            .chatCount(safe((long)e.getChatCount()))
            .visitCount(safe((long)e.getLoginCount()))
            .build())
        .toList();
}
```


```java
// After: 공통 변환 로직을 헬퍼로 통일

public DailyMetricPoint getTodayMetrics() {
    LocalDate today = LocalDate.now();
    return loadTodayMetrics(today);
}

public List<DailyMetricPoint> getDailyRange(LocalDate start, LocalDate end) {
    return dailyMetricsRepository.findAllByStatDateBetween(start, end).stream()
        .map(this::toDailyMetricPoint)
        .toList();
}

private DailyMetricPoint toDailyMetricPoint(DailyMetricsEntity e) {
    return DailyMetricPoint.builder()
        .date(e.getStatDate())
        .chatCount(safe((long) e.getChatCount()))
        .visitCount(safe((long) e.getLoginCount()))
        .build();
}
```


**요지**

- 동일한 DailyMetricPoint 변환 로직을 `toDailyMetricPoint` 로 모아서, 계산 규칙 변경 시 한곳만 수정하면 되게 만들었다.[^4][^1]

***

### 1-3. getWeeklyMetrics – 주차 그룹핑/정렬 로직 분해

```java
// Before: 한 메서드 안에서 그룹핑 + 합계 + 주차 계산 + 정렬까지 모두 처리

public List<WeeklyMetricPoint> getWeeklyMetrics(int weeks) {
    LocalDate end = LocalDate.now();
    LocalDate start = end.minusWeeks(weeks - 1).with(DayOfWeek.MONDAY);
    WeekFields wf = WeekFields.of(Locale.KOREA);
    Map<String, List<DailyMetricsEntity>> byWeek = dailyMetricsRepository
        .findAllByStatDateBetween(start, end).stream()
        .collect(Collectors.groupingBy(e -> {
            int y = e.getStatDate().get(wf.weekBasedYear());
            int w = e.getStatDate().get(wf.weekOfWeekBasedYear());
            return y + "-" + w;
        }));
    return byWeek.entrySet().stream().map(entry -> {
        List<DailyMetricsEntity> list = entry.getValue();
        long chats = list.stream().mapToLong(r -> safe((long)r.getChatCount())).sum();
        long visits = list.stream().mapToLong(r -> safe((long)r.getLoginCount())).sum();
        LocalDate any = list.get(0).getStatDate();
        int year = any.get(wf.weekBasedYear());
        int week = any.get(wf.weekOfWeekBasedYear());
        LocalDate weekStart = any.with(wf.weekOfWeekBasedYear(), week).with(DayOfWeek.MONDAY);
        LocalDate weekEnd = weekStart.plusDays(6);
        return WeeklyMetricPoint.builder()
            .year(year)
            .week(week)
            .chatCount(chats)
            .visitCount(visits)
            .start(weekStart)
            .end(weekEnd)
            .build();
    }).sorted((a,b) -> {
        int c = Integer.compare(a.getYear(), b.getYear());
        if (c != 0) return c;
        return Integer.compare(a.getWeek(), b.getWeek());
    }).toList();
}
```


```java
// After: 데이터 로드, 주차 그룹핑, WeeklyMetricPoint 변환, 정렬을 각 단계별 헬퍼로 분리

public List<WeeklyMetricPoint> getWeeklyMetrics(int weeks) {
    LocalDate end = LocalDate.now();
    LocalDate start = end.minusWeeks(weeks - 1L).with(DayOfWeek.MONDAY);
    WeekFields weekFields = WeekFields.of(Locale.KOREA);

    List<DailyMetricsEntity> metrics =
        dailyMetricsRepository.findAllByStatDateBetween(start, end);

    Map<String, List<DailyMetricsEntity>> groupedByWeek =
        groupByWeek(metrics, weekFields);

    List<WeeklyMetricPoint> points = groupedByWeek.values().stream()
        .map(list -> toWeeklyMetricPoint(list, weekFields))
        .toList();

    return sortWeeklyMetrics(points);
}

private Map<String, List<DailyMetricsEntity>> groupByWeek(
    List<DailyMetricsEntity> metrics, WeekFields wf
) {
    return metrics.stream()
        .collect(Collectors.groupingBy(e -> {
            int year = e.getStatDate().get(wf.weekBasedYear());
            int week = e.getStatDate().get(wf.weekOfWeekBasedYear());
            return year + "-" + week;
        }));
}

private WeeklyMetricPoint toWeeklyMetricPoint(
    List<DailyMetricsEntity> list, WeekFields wf
) {
    long chats = list.stream().mapToLong(r -> safe((long) r.getChatCount())).sum();
    long visits = list.stream().mapToLong(r -> safe((long) r.getLoginCount())).sum();
    LocalDate any = list.get(0).getStatDate();
    int year = any.get(wf.weekBasedYear());
    int week = any.get(wf.weekOfWeekBasedYear());
    LocalDate weekStart = any.with(wf.weekOfWeekBasedYear(), week).with(DayOfWeek.MONDAY);
    LocalDate weekEnd = weekStart.plusDays(6);
    return WeeklyMetricPoint.builder()
        .year(year)
        .week(week)
        .chatCount(chats)
        .visitCount(visits)
        .start(weekStart)
        .end(weekEnd)
        .build();
}

private List<WeeklyMetricPoint> sortWeeklyMetrics(List<WeeklyMetricPoint> points) {
    return points.stream()
        .sorted((a, b) -> {
            int c = Integer.compare(a.getYear(), b.getYear());
            if (c != 0) return c;
            return Integer.compare(a.getWeek(), b.getWeek());
        })
        .toList();
}
```


**요지**

- 하나의 거대한 스트림 체인 대신 “그룹핑 → 매핑 → 정렬” 단계로 쪼개서, 각 단계가 하는 일을 이름만으로 파악할 수 있게 했다.[^2][^1]

</details>

***

<details>
<summary><h1>2. 사용자/게시글 검색 & 삭제/가시성 변경</h1></summary>

### 2-1. findUsers – Specification 인라인 구성 → 빌더 메서드로 추출

```java
// Before: findUsers 안에서 바로 Specification 구성

public Page<AdminUserRow> findUsers(AdminUserSearchRequest request, Pageable pageable) {
    Specification<UserEntity> spec = (root, query, cb) -> {
        List<Predicate> predicates = new ArrayList<>();
        if (StringUtils.hasText(request.getQ())) {
            String pattern = "%" + request.getQ().toLowerCase() + "%";
            predicates.add(cb.or(
                cb.like(cb.lower(root.get("nickname")), pattern),
                cb.like(cb.lower(root.get("email")), pattern),
                cb.like(root.get("phoneNumber"), "%" + request.getQ() + "%")
            ));
        }
        if (StringUtils.hasText(request.getRole())) {
            predicates.add(cb.equal(root.get("role"), request.getRole()));
        }
        if (StringUtils.hasText(request.getGender())) {
            predicates.add(cb.equal(root.get("gender"), request.getGender()));
        }
        if (request.getAgeFrom() != null) {
            predicates.add(cb.greaterThanOrEqualTo(root.get("age"), request.getAgeFrom()));
        }
        if (request.getAgeTo() != null) {
            predicates.add(cb.lessThanOrEqualTo(root.get("age"), request.getAgeTo()));
        }
        return cb.and(predicates.toArray(new Predicate[^0]));
    };
    Page<UserEntity> page = userRepository.findAll(spec, pageable);
    return page.map(this::toUserRow);
}
```


```java
// After: Specification 생성 자체를 별도 메서드(buildUserSpecification)로 추출

public Page<AdminUserRow> findUsers(AdminUserSearchRequest request, Pageable pageable) {
    Specification<UserEntity> spec = buildUserSpecification(request);
    Page<UserEntity> page = userRepository.findAll(spec, pageable);
    return page.map(this::toUserRow);
}

private Specification<UserEntity> buildUserSpecification(AdminUserSearchRequest request) {
    return (root, query, cb) -> {
        List<Predicate> predicates = new ArrayList<>();

        if (StringUtils.hasText(request.getQ())) {
            String pattern = "%" + request.getQ().toLowerCase() + "%";
            predicates.add(cb.or(
                cb.like(cb.lower(root.get("nickname")), pattern),
                cb.like(cb.lower(root.get("email")), pattern),
                cb.like(root.get("phoneNumber"), "%" + request.getQ() + "%")
            ));
        }
        if (StringUtils.hasText(request.getRole())) {
            predicates.add(cb.equal(root.get("role"), request.getRole()));
        }
        if (StringUtils.hasText(request.getGender())) {
            predicates.add(cb.equal(root.get("gender"), request.getGender()));
        }
        if (request.getAgeFrom() != null) {
            predicates.add(cb.greaterThanOrEqualTo(root.get("age"), request.getAgeFrom()));
        }
        if (request.getAgeTo() != null) {
            predicates.add(cb.lessThanOrEqualTo(root.get("age"), request.getAgeTo()));
        }

        return cb.and(predicates.toArray(new Predicate[^0]));
    };
}
```


**요지**

- 검색 조건이 더 늘어나도 findUsers 본문은 변하지 않고, `buildUserSpecification` 만 수정하면 되도록 의존 방향을 뒤집었다.[^5][^1]

***

### 2-2. findPosts – 게시글 검색 Specification 추출

```java
// Before: findPosts 안쪽에서 바로 Specification 작성

public Page<AdminPostRow> findPosts(AdminPostSearchRequest request, Pageable pageable) {
    Specification<PostEntity> spec = (root, query, cb) -> {
        List<Predicate> predicates = new ArrayList<>();
        if (StringUtils.hasText(request.getQ())) {
            String pattern = "%" + request.getQ().toLowerCase() + "%";
            predicates.add(cb.or(
                cb.like(cb.lower(root.get("title")), pattern),
                cb.like(cb.lower(root.get("content")), pattern),
                cb.like(cb.lower(root.get("author").get("nickname")), pattern),
                cb.like(cb.lower(root.get("author").get("email")), pattern)
            ));
        }
        if (StringUtils.hasText(request.getVisibility()) && !"all".equalsIgnoreCase(request.getVisibility())) {
            boolean isPublic = PUBLIC.equalsIgnoreCase(request.getVisibility());
            predicates.add(cb.equal(root.get("isPublic"), isPublic));
        }
        return cb.and(predicates.toArray(new Predicate[^0]));
    };
    Page<PostEntity> page = postRepository.findAll(spec, pageable);
    return page.map(this::toPostRow);
}
```


```java
// After: 게시글용 Specification 빌더 분리

public Page<AdminPostRow> findPosts(AdminPostSearchRequest request, Pageable pageable) {
    Specification<PostEntity> spec = buildPostSpecification(request);
    Page<PostEntity> page = postRepository.findAll(spec, pageable);
    return page.map(this::toPostRow);
}

private Specification<PostEntity> buildPostSpecification(AdminPostSearchRequest request) {
    return (root, query, cb) -> {
        List<Predicate> predicates = new ArrayList<>();

        if (StringUtils.hasText(request.getQ())) {
            String pattern = "%" + request.getQ().toLowerCase() + "%";
            predicates.add(cb.or(
                cb.like(cb.lower(root.get("title")), pattern),
                cb.like(cb.lower(root.get("content")), pattern),
                cb.like(cb.lower(root.get("author").get("nickname")), pattern),
                cb.like(cb.lower(root.get("author").get("email")), pattern)
            ));
        }
        if (StringUtils.hasText(request.getVisibility())
            && !"all".equalsIgnoreCase(request.getVisibility())) {

            boolean isPublic = PUBLIC.equalsIgnoreCase(request.getVisibility());
            predicates.add(cb.equal(root.get("isPublic"), isPublic));
        }

        return cb.and(predicates.toArray(new Predicate[^0]));
    };
}
```


**요지**

- findPosts 메서드는 “페이지 요청 → repo 호출 → DTO 매핑”에만 집중하게 되고, 검색 조건 변경은 `buildPostSpecification` 에서만 관리하게 됐다.[^5][^1]

***

### 2-3. deletePost – 사용하지 않는 파라미터 제거

```java
// Before: reason 매개변수를 받지만 실제로 사용하지 않음

@Transactional
public void deletePost(Long id, String reason) {
    postRepository.deleteById(id);
}
```


```java
// After: 의미 없는 파라미터 제거, 테스트도 시그니처에 맞춰 수정

@Transactional
public void deletePost(Long id) {
    postRepository.deleteById(id);
}
```


**요지**

- 실제로 사용하지 않는 `reason` 파라미터를 제거해서, 메서드 시그니처가 진짜 사용하는 정보만 드러내게 했다.[^6][^1]
- 테스트도 `adminQueryService.deletePost(1L, "테스트 삭제")` → `adminQueryService.deletePost(1L)` 로 맞춰 정리됐다.[^1]

</details>

***

<details>
```
<summary><h1>3. UserDistribution – 통계 집계 로직 헬퍼 추출</h1></summary>
```

```java
// Before: getUserDistribution 안에 성별/연령 버킷 집계 로직이 모두 포함

public UserDistribution getUserDistribution() {
    java.util.List<UserRepository.GenderCount> genderRows =
        userRepository.countByGenderGroup();
    java.util.Map<String, Long> gender = genderRows.stream()
        .collect(java.util.stream.Collectors.toMap(
            row -> row.getGender() == null ? "UNKNOWN" : row.getGender(),
            UserRepository.GenderCount::getCnt
        ));

    java.util.List<UserRepository.AgeBucketCount> ageRows =
        userRepository.countByAgeBucketGroup();
    java.util.Map<String, Long> ageBuckets = ageRows.stream()
        .collect(java.util.stream.Collectors.toMap(
            UserRepository.AgeBucketCount::getBucket,
            UserRepository.AgeBucketCount::getCnt
        ));

    return UserDistribution.builder()
        .genderCounts(gender)
        .ageBuckets(ageBuckets)
        .build();
}
```


```java
// After: 성별/연령 그룹 집계를 각 헬퍼로 분리

public UserDistribution getUserDistribution() {
    Map<String, Long> genderCounts = loadGenderCounts();
    Map<String, Long> ageBuckets = loadAgeBucketCounts();

    return UserDistribution.builder()
        .genderCounts(genderCounts)
        .ageBuckets(ageBuckets)
        .build();
}

private Map<String, Long> loadGenderCounts() {
    List<UserRepository.GenderCount> genderRows =
        userRepository.countByGenderGroup();
    return genderRows.stream()
        .collect(Collectors.toMap(
            row -> row.getGender() == null ? "UNKNOWN" : row.getGender(),
            UserRepository.GenderCount::getCnt
        ));
}

private Map<String, Long> loadAgeBucketCounts() {
    List<UserRepository.AgeBucketCount> ageRows =
        userRepository.countByAgeBucketGroup();
    return ageRows.stream()
        .collect(Collectors.toMap(
            UserRepository.AgeBucketCount::getBucket,
            UserRepository.AgeBucketCount::getCnt
        ));
}
```


**요지**

- getUserDistribution 은 “UserDistribution 조립”에만 집중하고, 실제 집계 로직은 `loadGenderCounts` / `loadAgeBucketCounts` 로 분리됐다.[^2][^1]
- 성별/연령 버킷 로직을 다른 통계 API에서 재사용하거나, 버킷 정책을 바꿔야 할 때 수정 포인트가 명확해진다.[^7][^1]

</details>
