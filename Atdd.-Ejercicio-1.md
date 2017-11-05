# Ejercicio 1:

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

### Añade una nueva feature al proyecto

    Background:
        Given a customers with the following data:
          | id      | identityCard | name   | lastName  | email                           | phone     | avatar  |
          | abcdefg | 79986535X    | Alfred | Hitchcock | alfred.hitchcock@indiscreet.com | 636561241 | potatoe |

      Scenario: Register a new person successfully
        When a person is registered in the system with the following data:
          | id                  | name | lastName | idCard    | email         | termsAndConditions | mobilePhone |
          | 43r34t-rgertwe-rw43 | Bart | Simpson  | 50861048K | lmb@gmail.com | true               | 636589713   |
        Then the response must be "CREATED"
        And the response has links to
          | link | api        | href   |
          | self | ari-read | api/me |
        And therefore, it exists a customer, identified by "43r34t-rgertwe-rw43" with the following data:
          | name | lastName | idCard    | email         |
          | Bart | Simpson  | 50861048K | lmb@gmail.com |
        And the customer "50861048K" has a card with the following data:
          | type | bankingServiceCardId | pan              | image            | name | lastName |
          | tva  | 9afj98asdf           | 400000******2419 | virtual-card.png | Bart | Simpson  |


Ve al directorio directorio
Ejecuta en un terminal mvn clean test 

Crea un fichero con nombre tal y copia  
