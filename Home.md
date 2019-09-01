### Build and deploy
```
mvn clean install \
    && docker cp ./ /usr/local/tomcat/webapps/registrationservice.war \
    && echo 'Ready.'
```
### Check install

### Misc

Eine Kommandozeile (Bash) im Docker-Container öffnen:
```
docker container exec -it register bash
```


