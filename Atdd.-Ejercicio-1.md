## Primera parte: Poner el proyecto a funcionar.

### Consigue y compila el código del proyecto.

1. Fork del repositorio
2. `git clone https://github.com/rai22474/microservices-101.git`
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

Después de una reunión de planificación, el product owner del proyecto y el equipo han consensuado que se desea añadir a la aplicación una feature que permita al usuario configurar las notificaciones que recibe en su aplicación móvil. 

### Añade una nueva feature al proyecto.

    @deleteCustomer
    Feature: Customer edits his settings

      As a customer,
      In order to manage the notifications that application send to me
      I want to update my settings

      Scenario: a customer updates his notifications settings
        Given a customers with the following data:
          | id      | identityCard | name   | lastName  | email                           | phone     | avatar  |
          | abcdefg | 79986535X    | Alfred | Hitchcock | alfred.hitchcock@indiscreet.com | 636561241 | potatoe |
        When the customer "79986535X" updates his notifications to:
          | tooltips | alerts | news  | moneyRequests | moneyOrders |
          | false    | false  | false | false         | false       |
        Then the response must be "NO_CONTENT"
        And the customer "79986535X" has his notifications updated to
          | tooltips | alerts | news  | moneyRequests | moneyOrders |
          | false    | false  | false | false         | false       |

1. `cd ./acceptance-test/src/test/resources/features/customers/`
2. Crea nuevo fichero que se llame 'editSettings.feature'
3. Copia la feature anterior dentro del fichero.
4. Ejecuta `mvn clean test`

Resultado:

    @When("^the customer \"([^\"]*)\" updates his notifications to:$")
    public void the_customer_updates_his_notifications_to(String arg1, DataTable arg2) throws Throwable {
        // Write code here that turns the phrase above into concrete actions
        // For automatic transformation, change DataTable to one of
        // List<YourType>, List<List<E>>, List<Map<K,V>> or Map<K,V>.
        // E,K,V must be a scalar (String, Integer, Date, enum etc)
       throw new PendingException(); 
    }

    @Then("^the customer \"([^\"]*)\" has his notifications updated to$")
    public void the_customer_has_his_notifications_updated_to(String arg1, DataTable arg2) throws Throwable {
        // Write code here that turns the phrase above into concrete actions
        // For automatic transformation, change DataTable to one of
        // List<YourType>, List<List<E>>, List<Map<K,V>> or Map<K,V>.
        // E,K,V must be a scalar (String, Integer, Date, enum etc)
        throw new PendingException();
    }
...
    Tests run: 785, Failures: 0, Errors: 0, Skipped: 20

    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 14.072 s
    [INFO] Finished at: 2017-11-05T15:36:34+01:00
    [INFO] Final Memory: 21M/306M
    [INFO] ------------------------------------------------------------------------

### Implementa el paso que satisface la prueba.

En el paso anterior hemos observado que hay dos pasos que no están implementados para completar la característica:

1. Crea un fichero `WhenCustomerEditsHisSettings.java` en el directorio `acceptance-test/src/test/java/stepdefinitions/customers`
2. En el fichero `WhenCustomerEditsHisSettings.java` añade el siguiente código.

```
    package stepdefinitions.customers;    
    import cucumber.api.java.en.When;
    import io.ari.CucumberContext;
    import io.ari.RestClient;
    import io.ari.RestJsonReader;
    import jersey.repackaged.com.google.common.collect.ImmutableMap;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.test.context.ContextConfiguration;    
    import javax.ws.rs.core.Response;
    import java.util.List;
    import java.util.Map;
    
    @ContextConfiguration("classpath:cucumber.xml")
    public class WhenCustomerEditsHisSettings {
        @When("^the customer \"([^\"]*)\" updates his notifications to:$")
        public void the_customer_updates_his_settings_to(String customerIdCard, 
                                                         List<Map<String, Object>> updatedData) {
            Map<String, Object> notifications = updatedData.stream().findFirst().get();
            Map<String, Object> settings = ImmutableMap.of("notifications", notifications);
            String customerId = customersRegistry.getCustomerId(customerIdCard);
            Response settingsResponse = restClient.put("settings", 
                                                       settings, 
                                                       ImmutableMap.of("x-customer-id", customerId));

            cucumberContext.publishValue("response", settingsResponse);
            cucumberContext.publishValue("responseEntity", restJsonReader.read(settingsResponse));
	}

        @Autowired
        private CucumberContext cucumberContext;

        @Autowired
        private CustomersRegistry customersRegistry;

        @Autowired
        private RestClient restClient;

        @Autowired
        private RestJsonReader restJsonReader;
    }
``` 
    
Resultado:

```
Results :

Failed tests:   Then the response must be "NO_CONTENT"(Scenario: a customer updates his notifications settings): The response status must be the expected expected:<204> but was:<404>
  Scenario: a customer updates his notifications settings: The response status must be the expected expected:<204> but was:<404>

Tests run: 784, Failures: 2, Errors: 0, Skipped: 17

[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 15.439 s
[INFO] Finished at: 2017-11-05T16:17:55+01:00
[INFO] Final Memory: 24M/317M
...
```
La prueba debe fallar debido a que no hay ningún recurso que implemente el cambio de settings del usuario.

### Implementa el recurso que cambia los settings.

1. `cd src/main/java/io/ari/customers/resources`
2. Crea un fichero `SettingsResource.java` 
3. Copia el siguiente código

```
package io.ari.customers.resources;

import io.ari.customers.domain.Customer;
import io.ari.customers.domain.repositories.CustomersRepository;
import io.ari.customers.resources.assemblers.CustomerSettingsAssembler;
import io.ari.repositories.exceptions.EntityNotFound;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("settings")
public class SettingsResource {

    @RequestMapping(method = RequestMethod.PUT)
    public ResponseEntity updateSettings(@RequestHeader("x-customer-id") String customerId,
                                         @RequestBody Map<String, Object> settings) throws EntityNotFound {
        Customer customer = customerSettingsAssembler.convertDtoToExistingEntity(customerId, settings);
        customersRepository.update(customerId, customer);
        return ResponseEntity.noContent().build();
    }

    @Autowired
    private CustomersRepository customersRepository;

    @Autowired
    private CustomerSettingsAssembler customerSettingsAssembler;
}
```

4. Para el servidor antiguo Ctrl-C
5. `mvn clean package`
6. `java -jar ./target/ari-0.1.0.jar`
7. `cd acceptance-tests`
8. `mvn clean test`

Resultado:

```
Results :

Tests run: 280, Failures: 0, Errors: 0, Skipped: 1

[INFO] 
[INFO] --- maven-jar-plugin:2.6:jar (default-jar) @ ari ---
[INFO] Building jar: /Users/raimundoalegriallorente/Documents/workspace/microservices-101/target/ari-0.1.0.jar
[INFO] 
[INFO] --- spring-boot-maven-plugin:1.4.3.RELEASE:repackage (default) @ ari ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 10.541 s
[INFO] Finished at: 2017-11-05T16:36:13+01:00
[INFO] Final Memory: 34M/381M
[INFO] ------------------------------------------------------------------------

```
### Implementa el paso Then de la prueba

1. Crea un fichero `WhenCustomerEditsHisSettings.java` en el directorio `acceptance-test/src/test/java/stepdefinitions/customers`
2. En el fichero `ThenCustomerHasUpdatedSettings.java` añade el siguiente código.
 
```
package stepdefinitions.customers;

import cucumber.api.java.en.And;
import io.ari.RestClient;
import io.ari.RestJsonReader;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ContextConfiguration;

import javax.ws.rs.core.Response;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertTrue;

@ContextConfiguration("classpath:cucumber.xml")

public class ThenCustomerHasUpdatedSettings {

   @Then("^the customer \"([^\"]*)\" has his notifications updated to$")
   public void the_customer_has_his_settings_updated_to(String customerIdCard, List<Map<String, Object>> expectedData) {
       Map<String, Object> expectedSettings = expectedData.stream().findFirst().get();

       String customerId = customersRegistry.getCustomerId(customerIdCard);
       Map<String, Object> headers = new HashMap<>();
       headers.put("x-customer-id", customerId);

       Response response = requestSender.get("me", headers);

       Map<String, Object> customer = restJsonReader.read(response);
       Map<String, Object> settings = (Map<String, Object>) customer.get("settings");

       assertTrue("The settings must have a notifications map", settings.containsKey("notifications"));

       Map<String, Object> returnedSettings = (Map<String, Object>) customer.get("settings");
       Map<String, Object> notifications = (Map<String, Object>) returnedSettings.get("notifications");

       notifications.forEach((key, value) -> {
       assertTrue("The settings must have a " + key, expectedSettings.containsKey(key));
       assertEquals("The settings " + key + " must be the expected.", value, expectedSettings.get(key));
       });
    }

    @Autowired
    private RestClient requestSender;

    @Autowired
    private RestJsonReader restJsonReader;

    @Autowired
    private CustomersRegistry customersRegistry;
}
```
7. `mvn clean test`

Resultado:

```
Results :

Tests run: 280, Failures: 0, Errors: 0, Skipped: 1

[INFO] 
[INFO] --- maven-jar-plugin:2.6:jar (default-jar) @ ari ---
[INFO] Building jar: /Users/raimundoalegriallorente/Documents/workspace/microservices-101/target/ari-0.1.0.jar
[INFO] 
[INFO] --- spring-boot-maven-plugin:1.4.3.RELEASE:repackage (default) @ ari ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 10.541 s
[INFO] Finished at: 2017-11-05T16:36:13+01:00
[INFO] Final Memory: 34M/381M
[INFO] ------------------------------------------------------------------------

```
