# Update your `controller.java`
full code [here](https://github.com/him32223/demo/blob/main/src/main/java/com/example/demo/controller/controller.java)
```
model.addAttribute("person", loggedInUser);


return "dashboard";
}

//get profile page
@GetMapping("/profile")
public String getProfilePage(Model model, @RequestParam("id") Integer user_id) {
User user = Service.getUserById(user_id);
model.addAttribute("user", user);
	return "profile";
}
@PostMapping("/update-profile")
	    public String updateUserProfile(Model model, @ModelAttribute("user") User tmp, @RequestParam("id") Integer user_id) {
	        User user = Service.getUserById(user_id);

	        user.setFirstname(tmp.getFirstname());
	        user.setLastname(tmp.getLastname());
	        user.setCompany(tmp.getCompany());
	        user.setCity(tmp.getCity());
	        user.setCountry(tmp.getCountry());

	        Service.saveUser(user);

	        return "redirect:dashboard";
	    }

```

# Update your `userRespository.java`
```
@Query("SELECT u FROM User u WHERE u.username = :username")
	public User findUserByUsername(String username);
```
# Update your `Service.java`
```
public User getUserByUsername(String username) {
		return userRepository.findUserByUsername(username);
	}
```

# Update your `controller.java`
```
@GetMapping("/dashboard")
	public String getDashboardPage(Model model, @CurrentSecurityContext(expression = "authentication?.name") String username) {
		List<User> users = userService.retrieveAllUserProfile();
		model.addAttribute("users", users);
		
		//retrieve loggedinuser id
		User loggedInUser = userService.getUserByUsername(username);
		model.addAttribute("loggedinuser", loggedInUser);
		
		
		return "dashboard";
	}
```

# Update Spring Security
Now we need to permit to `profile.jsp`
```
.antMatchers(HttpMethod.GET, "/profile").permitAll()
```

# Now we will update the `dashboard` 
To get access to the profile page
```
<ul class="navbar-nav me-2 my-2 my-lg-0 navbar-nav-scroll" modelattribute="person" style="--bs-scroll-height: 100px;">
              <li class="nav-item dropdown">
                <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                  @<c:out value="${pageContext.request.remoteUser}" />
                </a>
                <ul class="dropdown-menu dropdown-menu-lg-end" >
                  <li><a class="dropdown-item" href="/profile?id=${person.id}">Profile</a></li>
                  <li><hr class="dropdown-divider"></li>
                  <li><a class="dropdown-item" href="/settings">Settings</a></li>
                  <li><a class="dropdown-item" href="/dashboard">Dashboard</a></li>
                </ul>
              </li>
      </ul>
            <button type="button" class="btn btn-danger">Logout</button>
        </div>

```
<img src="https://i.imgur.com/1RYDH4M.gif" witdh="600" height="337"/>


# Now we will create the `profile.jsp`
Full code will be [here](https://github.com/him32223/demo/blob/main/src/main/webapp/WEB-INF/jsp/profile.jsp)
```
   <section class="container col-lg-4" style="margin-top: 100px;">

   <form class="form-group" action="/update-profile" method="post" modelAttribute="user">
      	<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
    <div class="mb-3">
      <label class="form-label">ID: </label>
      <input class="form-control" name="id" value="${user.id}" aria-label="Store ID" readonly="true"/>
    </div>

    <div class="mb-3">
      <label class="form-label">*Username: </label>
      <input type="text" class="form-control" name="username" id="username" value="${user.username}" aria-label="username"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*Email: </label>
      <input type="email" class="form-control" name="email" id="email" value="${user.email}" aria-label="email"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*First Name: </label>
      <input class="form-control" name="firstname" id="firstname" value="${user.firstname}" aria-label="first name"
       />
    </div>

    <div class="mb-3">
      <label class="form-label">*Last Name: </label>
      <input class="form-control" name="lastname" id="lastname" value="${user.lastname}" aria-label="last name"
       />
    </div>
```
# Update your `Service.java`
```
public User getUserById(Integer id) {
		return userRepository.findById(id).get();
	}
```

# Demo
<img src="https://i.imgur.com/exwIR7w.gif" witdh="600" height="337"/>  
<img src="https://media.giphy.com/media/NEvPzZ8bd1V4Y/giphy.gif" witdh="600" height="337"/>



