# Update your ``Service`` class to Retrieve User Profile Information  
First we need to update the ``Service class`` and create a new method name `` retrieveAllUserProfile``  
dada
```
 // return all user's information, but hey, we may want to retrieve all except password right?! think about it!
		public List<User> retrieveAllUserProfile() {
			return userRepository.findAll();
		}
		
``` 

# Update the ``controller class`` to retrieve user info
Write a method to use ``Servic``e class function ``retrieveAllUserProfile()`` to return user's information.
```
// get dashboard page
		@GetMapping("/dashboard")
		public String getDashboardPage() {
		public String getDashboardPage(Model model) {
			List<User> users = Service.retrieveAllUserProfile();
			model.addAttribute("users", users);
			return "dashboard";
		}
```
# Now we need to create the ``dashboard page``
We are going to create a ``table`` in ``dashboard.jsp`` to show the user info
```
<table class="table card-body text-center">
        <thead>
          <tr>
            <th scope="col">#</th>
            <th scope="col">Username</th>
            <th scope="col">Email</th>
            <th scope="col">Password</th>
          </tr>
        </thead>
        <tbody>
          <c:if test="${not empty users}">
          <c:forEach var="user" items="${users}">
          <tr>
            <th scope="row">${user.id}</th>
            <td>${user.username}</td>
            <td>${user.email}</td>
            <td>${user.password}</td>
          </tr>
          </c:forEach>
          </c:if>
        </tbody>
      </table>
```

# Demo
<img src="https://i.imgur.com/469jOrM.gif" width= 600 height= 337 />  
<br>
<img src="https://media.giphy.com/media/yJFeycRK2DB4c/giphy.gif"/>
