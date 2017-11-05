## Primera parte: Poner el proyecto a funcionar

### Consigue y compila el código del proyecto

1. Fork del repositorio
2. `git clone `
3. Abre un terminal en el directorio del proyecto.
4. `mvn clean package`
    
Resultado:

    Tests run: 280, Failures: 0, Errors: 0, Skipped: 1

    [INFO] 
    [INFO] --- maven-jar-plugin:2.6:jar (default-jar) @ ari ---
    [INFO] Building jar: /Users/raimundoalegriallorente/Documents/workspace/ari/target/ari-0.1.0.jar
    [INFO] 
    [INFO] --- spring-boot-maven-plugin:1.4.3.RELEASE:repackage (default) @ ari ---
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 10.689 s
    [INFO] Finished at: 2017-11-05T11:28:52+01:00
    [INFO] Final Memory: 34M/319M
    [INFO] ------------------------------------------------------------------------

### Ejecuta el servidor 

Ejecuta `java -jar ./target/ari-0.1.0.jar`

Resultado:

     .   ____          _            __ _ _
     /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
    ( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
     \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
      '  |____| .__|_| |_|_| |_\__, | / / / /
     =========|_|==============|___/=/_/_/_/
     :: Spring Boot ::        (v1.4.3.RELEASE)

Abre otro terminal y ejecuta `curl -i http://localhost:8080/heartbeat`

Resultado:

    HTTP/1.1 200 
    X-Application-Context: application
    Content-Length: 0
    Date: Sun, 05 Nov 2017 12:38:17 GMT

### Ejecuta las pruebas de aceptación

1. `cd acceptance-test/`
2. `mvn clean test`

Resultado:

    Tests run: 784, Failures: 0, Errors: 0, Skipped: 16

    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 17.518 s
    [INFO] Finished at: 2017-11-05T13:43:51+01:00
    [INFO] Final Memory: 24M/314M
    [INFO] ------------------------------------------------------------------------

## Segunda parte: Añadir una nueva característica al proyecto



### Añade una nueva feature al proyecto

    @deleteCustomer
    Feature: Customer edits his settings

      As a customer,
      I want to update my settings

      Scenario: a customer updates his notifications settings
        Given a customers with the following data:
          | id      | identityCard | name   | lastName  | email                           | phone     | avatar  |
          | abcdefg | 79986535X    | Alfred | Hitchcock | alfred.hitchcock@indiscreet.com | 636561241 | potatoe |
        When the customer "79986535X" updates his notifications to:
          | tooltips | alerts | news  | coinJars | pots  | moneyRequests | moneyOrders |
          | false    | false  | false | false    | false | false         | false       |
        Then the response must be "NO_CONTENT"
        And the customer "79986535X" has his notifications updated to
          | tooltips | alerts | news  | coinJars | pots  | moneyRequests | moneyOrders |
          | false    | false  | false | false    | false | false         | false       |

1. `cd ./`Ve al directorio directorio
Ejecuta en un terminal mvn clean test 

Crea un fichero con nombre tal y copia  
