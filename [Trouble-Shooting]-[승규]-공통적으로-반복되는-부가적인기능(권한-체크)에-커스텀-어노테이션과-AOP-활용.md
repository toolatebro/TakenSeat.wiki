## AOP란?
AOP (Aspect-Oriented Programming, 관점 지향 프로그래밍) : 프로그램의 핵심 로직과는 별개로, 공통적으로 반복되는 부가적인기능(관심사)을 한 곳에 분리해서 모듈화하는 프로그래밍 방식 <br><br>
<a href="https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html">
Spring AOP 사용에 참고한 문서입니다.
<br><br>

## 문제
기존에 사용하던 권한 체크 방식은 각 API마다 사용되고 있기 때문에 공통적으로 반복된다고 판단이 되었다. (다예님 리뷰 감사합니다.)
```
@PostMapping
    public ResponseEntity<ApiResponseData<CouponResponseDto>> createCoupon(AuthenticatedUser authenticatedUser,
                                                                           @Valid @RequestBody CreateCouponRequestDto requestDto){
        if (authenticatedUser.getRole() == null ||
                !(authenticatedUser.getRole().equals("ADMIN") ||
                        authenticatedUser.getRole().equals("MANAGER"))) {
            return ResponseEntity.status(HttpStatus.FORBIDDEN)
                    .body(ApiResponseData.failure(ResponseCode.ACCESS_DENIED_EXCEPTION.getCode()
                            ,"접근 권한이 없습니다."));
        }
        CouponResponseDto couponInfo = couponService.createCoupon(requestDto.toDto(), authenticatedUser);

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(ApiResponseData.success(couponInfo));
    }
```
## 해결과정
이러한 문제는 향후 확장성과 유지보수에 어려움이 있기 때문에 Spring AOP를 활용하면서 Spring Security의 @PreAuthorize 기능과 유사하게 커스텀 어노테이션을 만들어서 사용해보기로 했습니다.
<br><br>
우선 커스텀 어노테이션을 만들기 위해 
```
// 어노테이션이 메서드와 클래스에 모두 적용될 수 있도록 지정
@Target({ElementType.METHOD, ElementType.TYPE})
// 어노테이션 정보를 런타임까지 유지 (AOP 에서 사용 가능)
@Retention(RetentionPolicy.RUNTIME)
public @interface RoleCheck {

    // 허용된 역할 목록 설정 (기본은 빈 배열 = 모든 역할 허용)
    Role[] allowedRoles() default {};
}
```
해당 인터페이스를 구현한 다음
<br><br>
```
@Aspect
@Component
public class RoleCheckAspect {

    // @RoleCheck 어노테이션이 메서드 또는 클래스에 붙은 경우를 가로챔
    @Around("@annotation(com.taken_seat.coupon_service.infrastructure.role.RoleCheck) || " +
            "@within(com.taken_seat.coupon_service.infrastructure.role.RoleCheck)")
    public Object checkRole(ProceedingJoinPoint joinPoint) throws Throwable {
                           .
                           .
                           .
    }
```
@Aspect를 달아줘서 공통 기능을 모듈화한 클래스로 만들어준다.
<br><br>
```
@RoleCheck(allowedRoles = {Role.ADMIN, Role.MANAGER})
```
이제 메서드 또는 클래스에 해당 커스텀 어노테이션을 달아주기만 하면 복잡하고 반복적이던 권한체크 로직을 한 줄로 끝낼 수 있게 되어서 유지보수성과 확장성을 고려할 수 있었습니다.