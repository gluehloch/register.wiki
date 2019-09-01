### Build and deploy
```
mvn clean install \
    && docker cp ./ /usr/local/tomcat/webapps/registrationservice.war \
    && echo 'Ready.'
```
### Check install

```
```


