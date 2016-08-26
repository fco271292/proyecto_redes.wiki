# Requerimientos para poder desplegar War de Grails 3.1   

## Java Development Kit Version 7   
http://www.oracle.com/technetwork/es/java/javase/downloads/jdk7-downloads-1880260.html   

## Tomcat Version 7.x.x   
http://tomcat.apache.org/   

## Ajustar dependencia Tomcat **(Se configuro previamente)**   
Esto se requiere porque Grails 3.x.x, incorpora una version nativa de Tomcat, si se deja como **compile** en vez de **provided** genera problemas al desempaquetar el War que se genera con 

```groovy 
grails war
```   
 
```groovy 
dependencies {
    provided "org.springframework.boot:spring-boot-starter-tomcat"
}
```   

## Archivo externo de configuracion   
Se debe agregar el archivo externo de configuracion de __Datasource__, en la ruta **/home/.rr_web/application-production.groovy** 



