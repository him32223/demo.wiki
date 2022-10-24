# Update your `dashboard.jsp`
We are going to add a search bar in the dashboard
```
<section>
        	<div class="container mt-3">
					<c:url var="search_url" value="/dashboard" />
					<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
                    <form:form role="search" action="${search_url}" method="post">
                        <div class="input-group">
                            	<input class="form-control" name="keyword" type="search" placeholder="Search" aria-label="Search">
                            	<button class="btn btn-success me-2" type="submit">Search</button>
                        </div>
                    </form:form>
            </div>
        </section>
```

# Update your Repository to construct query for search by keyword
```
	@Query(value = "SELECT s FROM User s WHERE s.username LIKE '%' || :keyword || '%'"
			+ " OR s.email LIKE '%' || :keyword || '%'"
			+ " OR s.firstname LIKE '%' || :keyword || '%'"
			+ " OR s.lastname LIKE '%' || :keyword || '%'"
			+ " OR s.company LIKE '%' || :keyword || '%'"
			+ " OR s.city LIKE '%' || :keyword || '%'"
			+ " OR s.country LIKE '%' || :keyword || '%'"
			)
	public List<User> search(@Param("keyword") String keyword);
```

# Update your `Servive.java`
Our search function/method is very straight-forward, we just use previously defined query of search.
```
public List<User> search(String keyword) {
		return userRepository.search(keyword);
	}
```

# Update your `controller.java`
In the code below, you can clearly see that, we try to re-use dashboard page (see the uri `/dashboard` of method `POST`) to present the result of our search. Other than this solution, we can construct a separate `search` page to view the result of the search. Other than search result, we can also view he number of result returned from our search.
```
@PostMapping("/dashboard")
	public void search(Model model, HttpServletRequest request) {
		String keyword = request.getParameter("keyword");
		List<User> users = userService.search(keyword);
		Integer count = users.size();
		
		model.addAttribute("count", count);
		model.addAttribute("users", users);
		//return "dashboard";
	}
```

# Demo
<img src="https://i.imgur.com/KrnclRD.gif" width="600" height="337"/>
<br>
<br>
<img src="https://media.giphy.com/media/26BGqofNXjxluwX0k/giphy.gif" width="600" height="337"/>