# First Install `java` and `maven` from these link
https://maven.apache.org/download.cgi
<br>
https://www.oracle.com/java/technologies/downloads/#jdk19-windows

# Once you have install `java`
Maven zip file unzip to c drive s

# Once you have install and unzip 
Open up `System Environment` on your pc
<br>
<img src="https://i.imgur.com/8Ih49EQ.png" width="600" height="337" />

# Then click on `Environment variable`
<img src="https://i.imgur.com/U1sNrLu.png" width="600" height="337" />

# Create a new `Java_Home` and `Maven_home` with the location you install
<img src="https://i.imgur.com/8pYPj3J.png" width="600" height="337" />

# Next you will want to add the address in `Path`
<img src="https://i.imgur.com/xipQMnT.gif" width="600" height="337" />

# Once done open up `command prompt` and type in the location of your project
<img src="https://i.imgur.com/OBWxYcC.gif" width="600" height="337" />

# Now type in this into command prompt and it will start downloading necessary dependencies and generate the report
The generated report will be located at `demo\target\site`
```
mvn surefire-report:report

```
<img src="https://i.imgur.com/u1X18Wj.gif" width="600" height="337" />




