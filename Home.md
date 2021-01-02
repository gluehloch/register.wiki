### Configuration

There are 3 possible candidates for a configuration file places:

* `${AWTOOLS_CONFDIR}/register/register.properties` The global configuration directory. `AWTOOLS_CONFDIR` is a defined environment variable.
  In production you find references here: `/etc/systemd/system/tomcat.service` as a defined env variable `/opt/conf`.
* `${user.home}/.register.properties`. User home directory.
* `classpath:/register.properties`. Only for development. Specially for test automation.

```Java
@PropertySource(ignoreResourceNotFound = true, value = {
        "file:${AWTOOLS_CONFDIR}/register/register.properties",
        "file:${user.home}/.register.properties",
        "classpath:/register.properties"})
```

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


