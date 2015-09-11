
# Installation

## Compile and Deploy

1. Clone the repository https://github.com/highway-to-urhell/highway-to-urhell-web.git
2. cd highway-to-urhell-web
3. mvn clean package. Maven generate in target the war
4. Deploy the war on your favorite appServer OR launch the application via the command 'mvn'. (the server start on port 8090)
5. Access the application via the url http://localhost:8090/core/app.html

## Custom the database
By default the base in h2, you can change the database with modification the file h2h.properties.

## Logs
You can custom the log with the files logback.xml

## Hibernate
We use Hibernate on the project, the configuration file is hibernate.properties. Be careful by default is hibernate.hbm2ddl.auto=update  

# Use the application

## configuration Agent
Change the properties into config.properties
`
time=REMOTE 
outputSystem=REMOTE
urlh2hweb=http://localhost:8090/core/api/ThunderEntry (url oh H2HWeb)
urlapplication=url of your application, example http://myapp:port/spring
typeAppz=JAVA
`
## launch the application

### HomePage
![homepage](https://github.com/highway-to-urhell/highway-to-urhell-web/blob/master/h2h-example/doc/img/pic1.png)

No data
When you launch the agent an application display in H2H-Web.

![](https://github.com/highway-to-urhell/highway-to-urhell-web/blob/master/h2h-example/doc/img/pic2.png)

Go to Apps
![apps](https://github.com/highway-to-urhell/highway-to-urhell-web/blob/master/h2h-example/doc/img/pic3.png)

App : launch "your App".
Paths : find all paths in your application.
Monitoring : Display the metrics performance. Response Time of all entry point.
Details monitoring : Display in datable ALL the metrics.
Details path : Historic Path

### Paths
![paths](https://github.com/highway-to-urhell/highway-to-urhell-web/blob/master/h2h-example/doc/img/pic4.png)

Find All Path : display all path
Launch analysis : agent h2h modify the code for integrate a counter in which entry point.

![paths](https://github.com/highway-to-urhell/highway-to-urhell-web/blob/master/h2h-example/doc/img/pic5.png)

### Monitoring

Example of "Live Monitoring entry point"
![](https://github.com/highway-to-urhell/highway-to-urhell-web/blob/master/h2h-example/doc/img/pic6.jpg)

# Settings

You can manage the list of applications.