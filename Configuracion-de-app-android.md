## Configuracion externa android   
Se agrega el archivo **gradle.properties** en la ruta **/home/.gradle/** donde se colocan los datos externos como son **usuario** **contraseña** **servidor**.    
 
```groovy
url_server="http://IP:Puerto"
user="usuario"
password="contraseña"
```   

En cuanto a la aplicacion Android, se hace referencia a esos valores en el archivo **build.gradle**, como se muestra:   

```groovy
 buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
            buildConfigField "String", "URL_SERVER", url_server
            buildConfigField 'String', 'USER', user
            buildConfigField 'String', 'PASSWORD', password
        }
        debug {
            buildConfigField 'String', 'URL_SERVER', url_server
            buildConfigField 'String', 'USER', user
            buildConfigField 'String', 'PASSWORD', password
        }
    }
```   

Con la configuracion anterior se podran invocar esos datos, desde cualquier punto de la aplicacion Android, haciendo uso de la notacion siguiente, donde se requiera.  
``` groovy
BuildConfig.USER
BuildConfig.PASSWORD
```   

