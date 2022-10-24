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
You can see the full code <a href="[985ba8a](https://github.com/him32223/demo/commit/985ba8a860702e28a053a6fd6ededa12e7a8cc88)">here</a>
```
@Column(name = "verification_code", length = 64)
private String verificationCode;

private boolean enabled;

// Generate Getters and Setters

```
