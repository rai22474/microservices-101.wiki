## Calcular el saldo de un MoneyRequestBundle

El objetivo de este ejercicio es desarrollar la prueba unitaria del método que calcula el montante total que se está pidiendo a una o varías personas mediante un MoneyRequestBundle.

En la versión actual el método está implementado para devolver siempre 10 euros, lo que hace que pasen las pruebas de acceptación, porque todas ellas requieren esa misma cantidad.

* Ir a la feature: /features/requestMoney/editMoneyRequestDraft.feature dentro del directorio microservices-101/acceptancetest/src/test/resources.
* Editar la feature:

```
   Scenario: Update an existing request draft
      Given a request draft with "10.0 EUR" to other customer with identifier "Y8197160C" with reason "the wedding 
         payment", created by the customer "79986535X"
      When the customer "79986535X" updates the money request draft, requesting "200.0 EUR" to the customer 
      "Y8197160C" with reason "by the face"
      Then the response must be "OK"
      And the money request draft doesn't have any errors
      And the money request draft has the following data:
      | reason      | totalAmount |
      | by the face | 200.0 EUR   |
```
* Ejecutar las pruebas de acceptación

1. `cd acceptance-test/`
2. `mvn clean test`

Resultado:

```
Failed tests:   And the money request draft has the following data:(Scenario: Update an existing request draft): The bundle amount is not the expected expected:<{value=200.0, currency=EUR}> but was:<{value=10.0, currency=EUR}>
  Scenario: Update an existing request draft: The bundle amount is not the expected expected:<{value=200.0, currency=EUR}> but was:<{value=10.0, currency=EUR}>

Tests run: 779, Failures: 2, Errors: 0, Skipped: 16

[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 12.278 s
[INFO] Finished at: 2018-01-23T18:44:39+01:00
[INFO] Final Memory: 24M/315M
[INFO] ------------------------------------------------------------------------
```

* Abre la clase /Users/raimundoalegriallorente/Documents/workspace/microservices-101/src/main/java/io/ari/moneyRequests/domain/MoneyRequestBundle.java
* Esta es la implementación actual del método calculateAmount:

```
public Money calculateAmount() {
    return new Money(new BigDecimal("10.0"), "EUR");
}
```
* Crear la clase MoneyRequestBundleTest.java en /Users/raimundoalegriallorente/Documents/workspace/microservices-101/test/main/java/io/ari/moneyRequests/domain
* Implementar las pruebas necesarias para implementar el método.
