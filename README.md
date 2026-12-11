# EXP05-Setting-Up-Spring-Security-in-a-Spring-Boot-Project

## NAME: V G SAIRAIMA
## REG NO : 212225040359
## AIM:
To write a program for setting up Spring Security in a Spring Boot project to secure endpoints with basic authentication and role-based access control.

## ALGORITHM:
Create a Spring Boot Project with the following dependencies:

Spring Web

Spring Security

Spring Boot DevTools (optional)

Add Spring Security dependency in pom.xml (if not using Spring Initializr).

Create a configuration class extending WebSecurityConfigurerAdapter (or using SecurityFilterChain for newer Spring versions).

Define an in-memory user with username, password, and roles using UserDetailsService.

Secure your REST endpoints using annotations or in the security config class.

Run and test the app using a browser or Postman:

Secure endpoints will prompt for username and password.

## PROGRAM CODE:
###pom.xml (Dependencies)
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
</dependencies>
### SecurityConfig.java (Spring Boot 3.x / Spring Security 6+)
```
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .anyRequest().authenticated()
            )
            .httpBasic();
        return http.build();
    }

    @Bean
    public InMemoryUserDetailsManager userDetailsService() {
        UserDetails user = User.withDefaultPasswordEncoder()
            .username("user")
            .password("password")
            .roles("USER")
            .build();
        return new InMemoryUserDetailsManager(user);
    }
}
```
###HelloController.java
@RestController
public class HelloController {

    @GetMapping("/public")
    public String publicEndpoint() {
        return "This is a public endpoint.";
    }

    @GetMapping("/private")
    public String privateEndpoint() {
        return "This is a secured endpoint. You are authenticated!";
    }
}
## OUTPUT

<img width="1913" height="962" alt="Screenshot 2026-12-02 203139" src="https://github.com/user-
attachments/assets/22bf1ffa-f1f9-44d6-b800-ecf39ae6af21" />

<img width="1917" height="953" alt="Screenshot 2026-12-02 203216" src="https://github.com/user-attachments/assets/5f9670b2-e217-45d1-ae0c-ccfa55979b2c" />

<img width="1912" height="957" alt="Screenshot 2026-12-02 203228" src="https://github.com/user-attachments/assets/45a16714-fef2-44cc-a470-63a26e629519" />

## RESULT:
Hence, to write a program for setting up Spring Security in a Spring Boot project to secure endpoints with basic authentication and role-based access control is successfully completed.


