# First We need to create a new file in `src/test/java` and name it `UserRespository.java`

# Now we will test the script to add new user 
```
@Test
	public void testCreateNewUser() {
		User user = new User();
		user.setUsername("bad");
		user.setEmail("add@gmail.com");
		user.setPassword("boo");
		
		User savedUser = entityManager.persistAndFlush(user); // retrive object using em
		
		assertThat(savedUser.getEmail()).isEqualTo(user.getEmail());
	}
```
<img src="https://i.imgur.com/mUjRfAU.gif" width="600" height="337"/>

# Next We will test the keyword search
```
@Test
	public void testSearchByKeyword() {
		String keyword = "bryan";
		List<User> results = userRepo.search(keyword);
		
		assertThat(results.size()).isEqualTo(userRepo.search(keyword).size());
	}
	
```
<img src="https://i.imgur.com/jVXhC9H.gif" width="600" height="337"/>

# Next we will find user by their email
```
@Test
	public void testFindUserByEmail() {
		String email = "bryanisawesome209@gmail.com";
		User user = userRepo.findUserByEmail(email);
		
		assertThat(user.getEmail()).isEqualTo(email);
	}
	
```
<img src="https://i.imgur.com/zCl2HLE.gif" width="600" height="337"/>

# Now will find user by their username
```
	@Test
	public void testFindUserByUsername() {
		String username = "admin";
		User user = userRepo.findUserByUsername(username);
		
		assertThat(user.getUsername()).isEqualTo(username);
	}
	
	
```
<img src="https://i.imgur.com/nL1Hd9U.gif" width="600" height="337"/>

# Now we will test deleting user by their ID
```
@Test
	public void testDeleteUserById() {
		User user = userRepo.findUserByUsername("test-admin");		
		userRepo.deleteById(user.getId()); // delete the user by id
		
		User deletedUser = userRepo.findUserByUsername("test-admin"); // test retrieve it back
		
		assertThat(deletedUser).isEqualTo(null);
	}
}
``` 
<img src="https://i.imgur.com/cSKB4aw.gif" width="600" height="337"/>
