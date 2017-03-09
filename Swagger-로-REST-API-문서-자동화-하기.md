## Swagger 설정

### Maven Dependency
~~~~
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger2</artifactId>
    <version>2.4.0</version>
</dependency>
~~~~

### Swagger 설정 Bean 등록
- SwaggerConfig.java를 생성
- PathSelectors.ant("/api/**") 의 경우 /api/ path를 가진 url들만 공개하겠다는 얘기인데, 모든 url들을 화면에 노출시키고 싶다면 /api를 지우면 된다.
~~~~
@Configuration
@EnableSwagger2
public class SwaggerConfig {
  @Bean public Docket api() {
    return new Docket(DocumentationType.SWAGGER_2)
      .select()
      .apis(RequestHandlerSelectors.any())  // 현재 RequestMapping으로 할당된 모든 URL 리스트를 추출
      .paths(PathSelectors.ant("/api/**"))  // 그중 /api/** 인 URL들만 필터링
      .build();
  }
}
~~~~

### Configuration Without Spring Boot
~~~~
@Configuration
@EnableWebMvc
@Import(SwaggerConfig.class)
public class SpringConfig extends WebMvcConfigurerAdapter {
	@Override
	public void addResourceHandlers(ResourceHandlerRegistry registry) {
	    registry.addResourceHandler("swagger-ui.html")
	      .addResourceLocations("classpath:/META-INF/resources/");
	 
	    registry.addResourceHandler("/webjars/**")
	      .addResourceLocations("classpath:/META-INF/resources/webjars/");
	}
}
~~~~

### Swagger-ui 확인
- Dependency 추가
~~~~
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>2.4.0</version>
</dependency>
~~~~~
- swagger-ui.html 
localhost:8080/{CONTEXT_ROOT}/swagger-ui.html 로 확인

### Swagger-ui 기능 테스트
각 Api 문서에서 "Try it out!" 을 클릭하여 필요 parameter 를 입력하고 테스트


참고 : http://jojoldu.tistory.com/31
http://www.baeldung.com/swagger-2-documentation-for-spring-rest-api