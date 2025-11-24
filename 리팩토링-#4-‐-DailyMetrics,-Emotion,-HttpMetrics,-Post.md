> Admin / Auth / Chat 정리본 이후에 진행한 리팩토링만 정리한 문서입니다.

---

## 1. DailyMetrics 연동

### 1.1 목표

- "일일 접속자 수 / 채팅 수" 증가 시점을 기능 단위에서 명확히 고정했다.
- 집계 로직은 `DailyMetricsService` 에만 두고, 컨트롤러에서 호출 시점을 보장하도록 테스트를 추가했다.

### 1.2 SocialAuthController 연동

소셜 로그인 시작 시 접속자 수를 증가시키도록, OAuth 인가 URL 리다이렉트 직전에 카운터를 올린다.

```java
@GetMapping("/{provider}/login")
public ResponseEntity<Void> login(@PathVariable String provider) {
    String authorizeUrl = socialOAuthService.buildAuthorizationUrl(provider);
    log.info("[SocialLogin][{}] authorize redirect: {}", provider, authorizeUrl);

    dailyMetricsService.increaseUserCount();

    return ResponseEntity.status(HttpStatus.FOUND)
            .header(HttpHeaders.LOCATION, authorizeUrl)
            .build();
}
```

테스트에서는 302 리다이렉트와 함께 `increaseUserCount()` 호출 여부를 검증한다.

```java
@Test
@DisplayName("GET /{provider}/login → 302 + Location, 접속자 수 증가")
void login_redirect_ok() throws Exception {
    String provider = "google";
    String authorizeUrl = "https://accounts.google.com/auth?dummy=1";

    given(socialOAuthService.buildAuthorizationUrl(provider)).willReturn(authorizeUrl);

    mockMvc.perform(get(BASE_URL + "/{provider}/login", provider))
        .andExpect(status().isFound())
        .andExpect(header().string(HttpHeaders.LOCATION, authorizeUrl));

    then(socialOAuthService).should().buildAuthorizationUrl(provider);
    then(dailyMetricsService).should().increaseUserCount();
}
```

---

## 2. Emotion 기능 정리 (EmotionParser / EmotionService / EmotionController)

### 2.1 EmotionParser 분리

GPT 응답 문자열에서 JSON 부분만 안전하게 잘라낸 뒤, 감정 비율 맵과 엔티티를 생성하는 책임을 전담하는 파서를 `service.emotion` 패키지로 분리했다.

#### 핵심 역할

- 순수 JSON, 앞뒤에 텍스트가 섞인 문자열, 완전히 잘못된 문자열까지 모두 처리.
- 파싱 실패 시 일관된 메시지로 `IllegalArgumentException` 발생.

```java
@Component
@RequiredArgsConstructor
public class EmotionParser {

    private static final String MESSAGE_INVALID_JSON = "invalid emotion json content";

    private final ObjectMapper objectMapper;

    public Map<String, Integer> parse(String content) {
        Map<String, Integer> parsed = tryParse(content);
        if (parsed != null) {
            return parsed;
        }

        int start = content.indexOf('{');
        int end = content.lastIndexOf('}');
        if (start < 0 || end <= start) {
            throw new IllegalArgumentException(MESSAGE_INVALID_JSON);
        }

        String json = content.substring(start, end + 1);
        Map<String, Integer> sliced = tryParse(json);
        if (sliced != null) {
            return sliced;
        }

        throw new IllegalArgumentException(MESSAGE_INVALID_JSON);
    }

    public EmotionEntity toEntity(String email, String text, Map<String, Integer> emotions) {
        return EmotionEntity.builder()
            .userEmail(email)
            .inputText(text)
            .happiness(emotions.getOrDefault("happiness", 0))
            .sadness(emotions.getOrDefault("sadness", 0))
            .anger(emotions.getOrDefault("anger", 0))
            .anxiety(emotions.getOrDefault("anxiety", 0))
            .calmness(emotions.getOrDefault("calmness", 0))
            .etc(emotions.getOrDefault("etc", 0))
            .createdAt(LocalDateTime.now())
            .build();
    }

    private Map<String, Integer> tryParse(String json) {
        try {
            return objectMapper.readValue(json, new TypeReference<Map<String, Integer>>() {});
        } catch (Exception e) {
            return null;
        }
    }
}
```

테스트에서는

- 순수 JSON 파싱,
- 앞뒤 텍스트가 섞인 경우 JSON 부분만 추출,
- JSON 구간이 전혀 없을 때 예외 발생,
- `toEntity()` 가 필드를 정확히 채우는지

를 검증한다.

### 2.2 EmotionService 책임 정리

EmotionService 는 다음 네 책임만 가지는 오케스트레이터로 정리했다.

1. 프롬프트 생성 (buildPrompt)
2. OpenAI API 호출 + 응답 구조 검증
3. EmotionParser 를 통한 JSON 파싱 + 엔티티 생성
4. EmotionRepository 저장 후 감정 맵 반환

```java
@Service
@RequiredArgsConstructor
public class EmotionService {

    private static final String MESSAGE_MODEL_RESPONSE_PARSING_FAILED = "모델 응답 파싱 실패";

    private final EmotionRepository emotionRepository;
    private final RestTemplate restTemplate;
    private final EmotionParser emotionParser;

    @Value("${openai.api.key}")
    private String apiKey;

    @Value("${openai.api.url}")
    private String apiUrl;

    @Transactional
    public Map<String, Integer> analyzeText(String email, String text) {
        String prompt = buildPrompt(text);

        Map<String, Object> body = Map.of(
            "model", "gpt-4o-mini",
            "messages", List.of(Map.of("role", "user", "content", prompt)),
            "temperature", 0.3,
            "max_tokens", 200
        );

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.setBearerAuth(apiKey);

        HttpEntity<Map<String, Object>> entity = new HttpEntity<>(body, headers);

        ResponseEntity<Map> response = restTemplate.exchange(
            apiUrl,
            HttpMethod.POST,
            entity,
            Map.class
        );

        Map<String, Object> responseBody = response.getBody();
        String content = extractContent(responseBody);

        Map<String, Integer> emotions = emotionParser.parse(content);
        EmotionEntity entityToSave = emotionParser.toEntity(email, text, emotions);
        emotionRepository.save(entityToSave);

        return emotions;
    }

    private String buildPrompt(String text) {
        return String.format(
            "다음 문장을 감정별 비율(%%)로 분석해줘.%n"
                + "감정 카테고리: happiness, sadness, anger, anxiety, calmness, etc%n"
                + "문장: "%s"%n%n"
                + "반드시 총합이 100이 되도록 하고,%n"
                + "JSON만 출력:%n"
                + "{"happiness": 40, "sadness": 20, "anger": 10, "anxiety": 10, "calmness": 20, "etc": 0}",
            text
        );
    }

    @SuppressWarnings("unchecked")
    private String extractContent(Map<String, Object> body) {
        if (body == null) {
            throw new IllegalStateException(MESSAGE_MODEL_RESPONSE_PARSING_FAILED);
        }

        Object choicesObj = body.get("choices");
        if (!(choicesObj instanceof List<?> choices) || choices.isEmpty()) {
            throw new IllegalStateException(MESSAGE_MODEL_RESPONSE_PARSING_FAILED);
        }

        Object first = choices.get(0);
        if (!(first instanceof Map<?, ?> firstMap)) {
            throw new IllegalStateException(MESSAGE_MODEL_RESPONSE_PARSING_FAILED);
        }

        Object messageObj = firstMap.get("message");
        if (!(messageObj instanceof Map<?, ?> messageMap)) {
            throw new IllegalStateException(MESSAGE_MODEL_RESPONSE_PARSING_FAILED);
        }

        Object content = messageMap.get("content");
        return java.util.Optional.ofNullable(content)
            .map(Object::toString)
            .orElseThrow(() -> new IllegalStateException(MESSAGE_MODEL_RESPONSE_PARSING_FAILED));
    }
}
```

테스트에서는

- 정상 플로우: OpenAI → Parser → Entity 저장까지 호출 순서와 반환 맵을 검증,
- OpenAI 응답 구조 이상: `IllegalStateException("모델 응답 파싱 실패")`,
- EmotionParser 가 예외를 던지는 경우: 예외가 그대로 전파되고 Repository 는 호출되지 않음을 검증했다.

### 2.3 EmotionController + WebMvcTest

컨트롤러는 Bean Validation 과 서비스 호출 위임만 담당하는 얇은 계층으로 유지했다.

```java
@RestController
@RequestMapping("/api/emotion")
@RequiredArgsConstructor
public class EmotionController {

    private final EmotionService emotionService;

    @PostMapping("/analyze")
    public ResponseEntity<Map<String, Integer>> analyzeEmotion(
        @Valid @RequestBody EmotionRequest request
    ) {
        Map<String, Integer> result =
            emotionService.analyzeText(request.getEmail(), request.getText());
        return ResponseEntity.ok(result);
    }
}
```

테스트는 `MockMvcBuilders.standaloneSetup` + Validator 로,

- 유효 요청 시 200 + 감정 맵 JSON,
- Bean Validation 위반 시 400 + 서비스 미호출

을 검증한다.

---

## 3. HttpMetricsDumpController (내부 HTTP 메트릭 덤프)

### 3.1 목표

- `http.server.requests` 타이머들을 내부용 JSON API 로 덤프해, URI/메서드/상태별 요청 수와 지연 시간(총합/평균/최대/퍼센타일)을 한 번에 확인할 수 있게 한다.
- 필터링과 0카운트 제외 옵션을 지원해, 운영 시 원하는 시리즈만 골라 볼 수 있도록 한다.

### 3.2 핵심 구현 요약

```java
@RestController
@RequestMapping(path = "/internal/metrics", produces = MediaType.APPLICATION_JSON_VALUE)
public class HttpMetricsDumpController {

    private final MeterRegistry registry;

    public HttpMetricsDumpController(MeterRegistry registry) {
       this.registry = registry;
    }

    @GetMapping("/http-server-requests")
    public Map<String, Object> dumpHttpServerRequests(
       @RequestParam(required = false) String uri,
       @RequestParam(required = false) String method,
       @RequestParam(required = false) String status,
       @RequestParam(defaultValue = "false") boolean includeZero,
       @RequestParam(defaultValue = "true") boolean includePercentiles
    ) {
       Collection<Timer> timers = registry.find("http.server.requests").timers();

       List<Map<String, Object>> rows = new ArrayList<>();
       for (Timer t : timers) {
          Meter.Id id = t.getId();
          Map<String, String> tags = id.getTags().stream()
             .collect(Collectors.toMap(Tag::getKey, Tag::getValue, (a, b) -> a, LinkedHashMap::new));

          String tagUri = tags.getOrDefault("uri", "unknown");
          String tagMethod = tags.getOrDefault("method", "unknown");
          String tagStatus = tags.getOrDefault("status", "unknown");

          if (!matches(uri, tagUri)) continue;
          if (!matches(method, tagMethod)) continue;
          if (!matches(status, tagStatus)) continue;

          long count = t.count();
          if (!includeZero && count == 0L) continue;

          double totalSec = t.totalTime(TimeUnit.SECONDS);
          double maxSec = safeMaxSeconds(t);
          Double avgSec = (count > 0) ? totalSec / count : null;

          Double p95Sec = null;
          Double p99Sec = null;
          if (includePercentiles) {
             HistogramSnapshot snap = t.takeSnapshot();
             p95Sec = extractPercentileSeconds(snap, 0.95);
             p99Sec = extractPercentileSeconds(snap, 0.99);
          }

          Map<String, Object> row = new LinkedHashMap<>();
          row.put("name", id.getName());
          row.put("uri", tagUri);
          row.put("method", tagMethod);
          row.put("status", tagStatus);
          row.put("exception", tags.getOrDefault("exception", "none"));
          row.put("outcome", tags.getOrDefault("outcome", "unknown"));
          row.put("count", count);
          row.put("totalTimeSeconds", round(totalSec, 9));
          row.put("avgSeconds", avgSec != null ? round(avgSec, 9) : null);
          row.put("maxSeconds", round(maxSec, 9));
          row.put("p95Seconds", p95Sec != null && !p95Sec.isNaN() ? round(p95Sec, 9) : null);
          row.put("p99Seconds", p99Sec != null && !p99Sec.isNaN() ? round(p99Sec, 9) : null);
          rows.add(row);
       }

       rows.sort(Comparator
          .comparing((Map<String, Object> m) -> (String) m.get("uri"))
          .thenComparing(m -> (String) m.get("method"))
          .thenComparing(m -> (String) m.get("status")));

       Map<String, Object> payload = new LinkedHashMap<>();
       payload.put("timestamp", Instant.now().toString());
       payload.put("seriesCount", rows.size());
       payload.put("data", rows);
       return payload;
    }
}
```

### 3.3 단위 테스트 요약

`SimpleMeterRegistry` 를 사용해 실제 Timer 를 등록한 뒤, 컨트롤러 메서드를 직접 호출하여 다음을 검증했다.

- 기본 호출 시 `timestamp`, `seriesCount`, `data` 구조가 올바른지.
- 특정 `uri/method/status` 필터와 `includeZero` 조합이 기대한 시리즈만 반환하는지.

```java
@Test
@DisplayName("dumpHttpServerRequests - 모든 시리즈를 덤프하고 기본 필드를 채운다")
void dumpHttpServerRequests_basic() {
    MeterRegistry registry = new SimpleMeterRegistry();
    HttpMetricsDumpController controller = new HttpMetricsDumpController(registry);

    Timer t1 = Timer.builder("http.server.requests")
        .tag("uri", "/api/foo")
        .tag("method", "GET")
        .tag("status", "200")
        .register(registry);
    t1.record(100, MILLISECONDS);
    t1.record(200, MILLISECONDS);

    Map<String, Object> payload =
        controller.dumpHttpServerRequests(null, null, null, false, false);

    assertThat(payload.get("timestamp")).isInstanceOf(String.class);
    assertThat(payload.get("seriesCount")).isEqualTo(1);
}
```

---

## 4. Post 기능 (PostService / PostController)

### 4.1 도메인 상수 정리

- 게시글 공개 범위는 `PostConstants.Visibility` 의 두 상수만 사용한다.

```java
public final class PostConstants {

    public static final class Visibility {
       public static final String PUBLIC = "public";
       public static final String PRIVATE = "private";
       private Visibility() {}
    }

    public static final class Status {
       public static final String ACTIVE = "active";
       public static final String DELETED = "deleted";
       private Status() {}
    }

    private PostConstants() {}
}
```

### 4.2 PostService 리팩토링 포인트

- `PostMapper` 를 도입해 엔티티 ↔ DTO 변환, 제목 정규화, 리스트 변환 등을 전담하게 했다.
- PostService 는 다음 책임만 가진다.
  - 입력 검증 및 도메인 예외 (`BadRequestException`, `NotFoundException`, `ForbiddenException`).
  - `UserRepository` / `PostRepository` 를 사용한 조회/저장.
  - `PostMapper` 를 통한 DTO 변환.
  - 권한 검증 로직(`validateUserPermission`)에서 ADMIN 역할과 작성자 일치 여부를 판단.
- `getPostCountByVisibility` / `getRecentPosts` 등 조회 유틸도 입력 검증을 추가해 방어적으로 변경했다.

테스트에서는 Create / Read / Update / Delete + 유틸 전체에 대해

- 정상 흐름,
- 잘못된 ID / 이메일 / limit,
- 권한 없음,
- 빈 내용 등

을 각 예외 타입/메시지까지 포함해 검증한다.

### 4.3 PostController 정리 (얇은 컨트롤러)

- HTTP 레벨에서 할 일만 담당하도록 유지했다.
  - 요청 DTO 검증(@Valid)
  - SecurityUtil 을 통한 이메일 확보
  - 응답을 `ApiResponse<T>` 로 래핑
  - 실패는 서비스 예외 전파 → 전역 Advice 가 ProblemDetail 로 처리

```java
@RestController
@RequestMapping("/api/posts")
@RequiredArgsConstructor
public class PostController {

    private final PostService postService;
    private final SecurityUtil securityUtil;

    @GetMapping
    public ResponseEntity<ApiResponse<List<Detail>>> getAllPosts() {
        List<Detail> posts = postService.getAllPosts();
        return ResponseEntity.ok(ApiResponse.success(posts));
    }

    @GetMapping("/stats")
    public ResponseEntity<ApiResponse<Object>> getPostStats(Authentication authentication) {
        String userEmail = securityUtil.requirePrincipalEmail(authentication);
        long publicCount = postService.getPostCountByVisibility(userEmail, PUBLIC);
        long privateCount = postService.getPostCountByVisibility(userEmail, PRIVATE);
        Object stats = Map.of(
            "publicCount", publicCount,
            "privateCount", privateCount,
            "totalCount", publicCount + privateCount
        );
        return ResponseEntity.ok(ApiResponse.success(stats));
    }
}
```

### 4.4 PostController WebMvcTest

Admin / Chat 테스트 스타일을 그대로 가져와 `WebMvcTest + @MockitoBean + TestSecurityConfig` 로 컨트롤러만 검증한다.

- 인증/인가
  - 인증 없음 → 401 (예: `/api/posts/my`)
  - ROLE_USER / ROLE_ADMIN 에 따른 접근 제어 (`@PreAuthorize`, `hasRole('ADMIN')`).
- 성공 시
  - 응답 status, `ApiResponse.success` 구조,
  - JSON 내 데이터 필드(id, title, userEmail, counts 등).
- 실패 시
  - 존재하지 않는 게시글 상세 조회 → 404 + `success=false`
  - 삭제 시 NotFoundException → 404 ProblemDetail (전역 Advice 매핑)

```java
@WebMvcTest(
    controllers = PostController.class,
    excludeFilters = {
        @Filter(type = FilterType.ASSIGNABLE_TYPE, classes = {
            JwtAuthenticationFilter.class,
            SecurityConfig.class,
            CustomUserDetailsService.class
        })
    }
)
@AutoConfigureMockMvc(addFilters = true)
@Import(TestSecurityConfig.class)
@EnableMethodSecurity(prePostEnabled = true)
class PostControllerTest {

    @Autowired MockMvc mockMvc;
    @Autowired ObjectMapper objectMapper;

    @MockitoBean PostService postService;
    @MockitoBean SecurityUtil securityUtil;
    @MockitoBean(name = "postAuth") PostAuth postAuth;

    @Test
    @WithMockUser(username = "user@example.com", roles = "USER")
    void getPostStats_ok() throws Exception {
        String email = "user@example.com";
        given(securityUtil.requirePrincipalEmail(any())).willReturn(email);
        given(postService.getPostCountByVisibility(email, PUBLIC)).willReturn(3L);
        given(postService.getPostCountByVisibility(email, PRIVATE)).willReturn(2L);

        mockMvc.perform(get("/api/posts/stats"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.publicCount").value(3))
            .andExpect(jsonPath("$.data.privateCount").value(2))
            .andExpect(jsonPath("$.data.totalCount").value(5));
    }
}
```

이로써 DailyMetrics / Emotion / HttpMetrics / Post 관련 리팩토링은

- 컨트롤러: 얇게 유지 + WebMvcTest 로 HTTP 계약 고정,
- 서비스/헬퍼: 책임 분리 + Mockito 기반 단위 테스트,
- 도메인 상수: 실제 정의된 값만 사용하는 방향

까지 정리된 상태.