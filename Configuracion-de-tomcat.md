## Configuración Tomcat      
Se agrega el archivo **setenv.sh** al usar **Linux**, para el caso de **Windows** sera **setenv.bat**, en la ruta **apache-tomcat-x.x.x/bin**, con la finalidad de evitar `java.lang.OutOfMemoryError: PermGen`, lo cual es causado porque se termina la memoria de la Java Virtual Machine _JVM_.   

`Windows`
```groovy
set "JAVA_OPTS=%JAVA_OPTS% -Xms128m -Xmx1024m -XX:MaxPermSize=256m -server"
```   

`Linux`
```groovy
export CATALINA_OPTS="$CATALINA_OPTS -Xms1024m"
export CATALINA_OPTS="$CATALINA_OPTS -Xmx2048m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:PermSize=256m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:MaxPermSize=256m"
export CATALINA_OPTS="$CATALINA_OPTS -Xss2m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:+UseConcMarkSweepGC"
export CATALINA_OPTS="$CATALINA_OPTS -XX:+CMSClassUnloadingEnabled"
```   
Recomendaciones sobre la configuracion de Tomcat   
https://docs.oracle.com/cd/E40520_01/integrator.311/integrator_install/src/cli_ldi_server_config.html