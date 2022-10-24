# Add to the `pom.xml`
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```




# Add your email details to your `application proprties`
```
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=bryanisawesome209@gmail.com	
spring.mail.password=2001Bryan
spring.mail.username=wko.007007@gmail.com	
spring.mail.password=uqwobekweiydynjf
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

# Add the verification code in `UserRepository.java` 
```
@Query("SELECT u FROM User u WHERE u.verificationCode = ?1")
public User findUserByVerificationCode(String code);
```

# Next Update your `User.java`  
You can see the full code [here](https://github.com/him32223/demo/blob/main/src/main/java/com/example/demo/entity/User.java)
```
@Column(name = "verification_code", length = 64)
private String verificationCode;

private boolean enabled;

// Generate Getters and Setters

```
# Next we will update the `Service.java`  
Code are too the full code will be [here](https://github.com/him32223/demo/blob/main/src/main/java/com/example/demo/entity/Service.java)
```
 public class Service {

	private static String siteURL = "http://localhost:8080";

	@Autowired
	private UserRepository userRepository;
	

	@Autowired
    private PasswordEncoder passwordEncoder;
     
    @Autowired
    private JavaMailSender mailSender;
    
    
	
	// save, update user object
	private JavaMailSender mailSender;

	// save/update user object
```  
# Update the `controller.java`  
```
private String getSiteURL(HttpServletRequest request) {
    String siteURL = request.getRequestURL().toString();
    return siteURL.replace(request.getServletPath(), "");
}  
 
@GetMapping("/verify")
public String verifyUser(@Param("code") String code) {
    if (Service.verify(code)) {
        return "verify_success";
    } else {
    	
    }
        return "verify_fail";
}
```  

# Create two new jsp
We will create two new jsp called [verify_fail.jsp](https://github.com/him32223/demo/blob/main/src/main/webapp/WEB-INF/jsp/verify_fail.jsp) and [verify_success](https://github.com/him32223/demo/blob/main/src/main/webapp/WEB-INF/jsp/verify_success.jsp)

# Demo
<img src="https://i.imgur.com/uAxKfno.gif" width= 600 height= 337 />

