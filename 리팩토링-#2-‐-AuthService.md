####인증 기능/비즈니스 로직에 대한 서비스 리팩토링 정리입니다.

---

<details>
<summary><h2>1. 로그인 플로우 정리 (인증/토큰/로그 기록 분리)</h2></summary>

### 1-1. `loginAndSetCookie` – 한 메서드에 얽혀 있던 책임 분리

```
// Before: 인증 + 토큰 생성 + 쿠키 설정 + 마지막 로그인 기록 + 통계 카운트까지 한 메서드에 모두 포함

@Transactional
public void loginAndSetCookie(LoginRequest request, HttpServletResponse response) {
    // 1. 사용자 인증
    UserEntity user = authenticateUser(request);

    // 2. JWT 토큰 생성 및 쿠키 설정
    String token = jwtUtil.generateToken(user.getEmail());
    jwtUtil.setJwtCookie(response, token);

    // 3. 마지막 로그인 시간 업데이트
    updateLastLogin(user.getEmail());

    // 4. 일일 접속자 수 카운트 증가
    dailyMetricsService.increaseUserCount();

    log.info("로그인 성공: {}", user.getEmail());
}
```

```
// After: 인증, 토큰 발급, 로그인 성공 기록을 역할별 메서드로 분리

@Transactional
public void loginAndSetCookie(LoginRequest request, HttpServletResponse response) {
    UserEntity user = authenticateUser(request);

    issueJwtCookie(response, user.getEmail());
    recordLoginSuccess(user.getEmail());
}

private void issueJwtCookie(HttpServletResponse response, String email) {
    String token = jwtUtil.generateToken(email);
    jwtUtil.setJwtCookie(response, token);
}

private void recordLoginSuccess(String email) {
    updateLastLogin(email);
    dailyMetricsService.increaseUserCount();
    log.info("로그인 성공: {}", email);
}
```
[attached_file:1049]

---

### 1-2. 로그인/예외 메시지 상수화

```
// Before: 하드코딩된 에러 메시지

private UserEntity authenticateUser(LoginRequest request) {
    UserEntity user = userRepository.findByEmail(request.getEmail())
        .orElseThrow(() -> new UnauthorizedException("이메일 또는 비밀번호가 잘못되었습니다."));

    if (!passwordEncoder.matches(request.getPassword(), user.getPassword())) {
        throw new UnauthorizedException("이메일 또는 비밀번호가 잘못되었습니다.");
    }

    return user;
}
```

```
// After: 메시지 상수화로 예외 메시지/코드 관리 일원화

private static final String MESSAGE_INVALID_LOGIN = "이메일 또는 비밀번호가 잘못되었습니다.";

private UserEntity authenticateUser(LoginRequest request) {
    UserEntity user = userRepository.findByEmail(request.getEmail())
        .orElseThrow(() -> new UnauthorizedException(MESSAGE_INVALID_LOGIN));

    if (!passwordEncoder.matches(request.getPassword(), user.getPassword())) {
        throw new UnauthorizedException(MESSAGE_INVALID_LOGIN);
    }
    return user;
}
```
[attached_file:1049]

</details>

---

<details>
<summary><h2>2. 아이디 찾기/비밀번호 재설정 플로우 정리</h2></summary>

### 2-1. 아이디 찾기 – 조회/마스킹/로깅 책임 분리

```
// Before: 메인 메서드 안에서 Optional 처리 + 예외 + 마스킹 + 로깅까지 처리

@Transactional(readOnly = true)
public String findAndMaskUserEmail(FindIdRequest request) {
    Optional<UserEntity> optionalUser = userRepository
        .findByPhoneNumberAndNickname(request.getPhoneNumber(), request.getNickname());

    if (optionalUser.isEmpty()) {
        log.warn("아이디 찾기 실패 - 전화번호: {}, 닉네임: {}",
            request.getPhoneNumber(), request.getNickname());
        throw new NotFoundException("일치하는 회원 정보를 찾을 수 없습니다.");
    }

    String email = optionalUser.get().getEmail();
    String maskedEmail = maskEmail(email);
    log.info("아이디 찾기 성공: {}", email);
    return maskedEmail;
}
```

```
// After: 조회 로직을 findUserByPhoneAndNickname 으로 분리 + 메시지 상수화

private static final String MESSAGE_FIND_ID_NOT_FOUND = "일치하는 회원 정보를 찾을 수 없습니다.";

@Transactional(readOnly = true)
public String findAndMaskUserEmail(FindIdRequest request) {
    UserEntity user = findUserByPhoneAndNickname(request);

    String email = user.getEmail();
    String maskedEmail = maskEmail(email);
    log.info("아이디 찾기 성공: {}", email);
    return maskedEmail;
}

private UserEntity findUserByPhoneAndNickname(FindIdRequest request) {
    Optional<UserEntity> optionalUser = userRepository
        .findByPhoneNumberAndNickname(request.getPhoneNumber(), request.getNickname());

    if (optionalUser.isEmpty()) {
        log.warn("아이디 찾기 실패 - 전화번호: {}, 닉네임: {}",
            request.getPhoneNumber(), request.getNickname());
        throw new NotFoundException(MESSAGE_FIND_ID_NOT_FOUND);
    }
    return optionalUser.get();
}
```
[attached_file:1049]

---

### 2-2. 비밀번호 재설정 – 조회/검증/재설정 단계 명확화

```
// Before: resetPassword 하나에 조회 + 전화번호 검증 + 임시 비밀번호 생성 + 메일 발송 + 비밀번호 변경 + 예외 처리까지 모두 포함

@Transactional
public String resetPassword(ResetPasswordRequest request) {
    Optional<UserEntity> optionalUser = userRepository.findByEmail(request.getEmail());

    if (optionalUser.isEmpty()) {
        log.warn("존재하지 않는 이메일로 비밀번호 재설정 시도: {}", request.getEmail());
        throw new NotFoundException("해당 이메일로 등록된 계정이 없습니다.");
    }

    UserEntity user = optionalUser.get();
    if (!user.getPhoneNumber().equals(request.getPhoneNumber())) {
        log.warn("이메일과 전화번호가 일치하지 않습니다: {}", request.getEmail());
        throw new NotFoundException("이메일과 전화번호가 일치하지 않습니다.");
    }

    String tempPassword = generateTempPassword();

    try {
        sendTempPasswordEmail(user.getEmail(), tempPassword);
        user.setPassword(passwordEncoder.encode(tempPassword));
        userRepository.save(user);
        log.info("비밀번호 재설정 완료: {}", user.getEmail());
        return tempPassword;
    } catch (Exception e) {
        log.error("비밀번호 재설정 실패: {}", e.getMessage());
        throw new RuntimeException("임시 비밀번호 발송에 실패했습니다.", e);
    }
}
```

```
// After: findUserByEmail / validatePhoneNumber / resetPasswordWithTemp 로 단계 분리 + 메시지 상수화

private static final String MESSAGE_RESET_EMAIL_NOT_FOUND = "해당 이메일로 등록된 계정이 없습니다.";
private static final String MESSAGE_RESET_PHONE_MISMATCH = "이메일과 전화번호가 일치하지 않습니다.";
private static final String MESSAGE_RESET_MAIL_FAIL = "임시 비밀번호 발송에 실패했습니다.";

@Transactional
public String resetPassword(ResetPasswordRequest request) {
    UserEntity user = findUserByEmail(request.getEmail());
    validatePhoneNumber(user, request.getPhoneNumber());

    String tempPassword = generateTempPassword();
    resetPasswordWithTemp(user, tempPassword);

    return tempPassword;
}

private UserEntity findUserByEmail(String email) {
    return userRepository.findByEmail(email)
        .orElseThrow(() -> {
            log.warn("존재하지 않는 이메일로 비밀번호 재설정 시도: {}", email);
            return new NotFoundException(MESSAGE_RESET_EMAIL_NOT_FOUND);
        });
}

private void validatePhoneNumber(UserEntity user, String phoneNumber) {
    if (!user.getPhoneNumber().equals(phoneNumber)) {
        log.warn("이메일과 전화번호가 일치하지 않습니다: {}", user.getEmail());
        throw new NotFoundException(MESSAGE_RESET_PHONE_MISMATCH);
    }
}

private void resetPasswordWithTemp(UserEntity user, String tempPassword) {
    try {
        sendTempPasswordEmail(user.getEmail(), tempPassword);
        user.setPassword(passwordEncoder.encode(tempPassword));
        userRepository.save(user);
        log.info("비밀번호 재설정 완료: {}", user.getEmail());
    } catch (Exception e) {
        log.error("비밀번호 재설정 실패: {}", e.getMessage());
        throw new RuntimeException(MESSAGE_RESET_MAIL_FAIL, e);
    }
}
```
[attached_file:1049]

---

### 2-3. 임시 비밀번호 생성 – 상수/랜덤 전략 개선

```
// Before: 매직 넘버 & Random 직접 생성

private String generateTempPassword() {
    int length = 12;
    String chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%";
    StringBuilder sb = new StringBuilder();
    Random random = new Random();

    for (int i = 0; i < length; i++) {
        sb.append(chars.charAt(random.nextInt(chars.length())));
    }

    return sb.toString();
}
```

```
// After: 상수화 + SecureRandom 기반 Random 필드로 승격

private static final int TEMP_PASSWORD_LENGTH = 12;
private static final String TEMP_PASSWORD_CHARS =
    "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%";

private final Random random = new SecureRandom();

private String generateTempPassword() {
    StringBuilder sb = new StringBuilder(TEMP_PASSWORD_LENGTH);
    for (int i = 0; i < TEMP_PASSWORD_LENGTH; i++) {
        int index = random.nextInt(TEMP_PASSWORD_CHARS.length());
        sb.append(TEMP_PASSWORD_CHARS.charAt(index));
    }
    return sb.toString();
}
```
[attached_file:1049]

</details>
```
