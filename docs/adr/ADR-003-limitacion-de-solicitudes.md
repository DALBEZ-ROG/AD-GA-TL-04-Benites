# ADR-003: Limitación de solicitudes en el API Gateway

- **Estado:** Aceptado
- **Fecha:** 26 de noviembre de 2026
- **Autores:** Elian Mendoza (equipo BBM)

## Contexto

En E1 el API Gateway hacía dos cosas: revisar el JWT y enrutar cada petición. FORM-TL-02 pide una tercera función, la limitación de solicitudes. El riesgo R05 de E1, la saturación de la API de pre-sustentaciones, también lo pedía.

Lo que pesa en la decisión:

- **La carga es poca, pero llega de golpe.** Hay de 10 a 12 estudiantes por período. Casi todos suben su informe en los últimos días antes de la semana 19, y RNF-05 pide 30 usuarios a la vez sin errores por saturación.
- **Un solo usuario puede llenar la cola.** Un botón presionado muchas veces, o un script mal hecho, puede mandar cientos de peticiones y dejar sin servicio a los demás.
- **Más adelante habrá réplicas.** En E3 el gateway puede tener más de una instancia, y el límite tiene que valer para todas juntas.

## Opciones consideradas

1. **Sin limitador.**
   - A favor: no agrega nada.
   - En contra: no cubre el riesgo R05 ni lo que pide la guía.
2. **Limitador en memoria del gateway**, por ejemplo con Bucket4j.
   - A favor: no necesita otra base.
   - En contra: cada instancia cuenta por su lado. Con dos instancias, cada usuario tendría el doble del límite.
3. **`RequestRateLimiter` de Spring Cloud Gateway con Redis.**
   - A favor:
     - viene con el gateway;
     - usa una cubeta de fichas guardada en Redis, así que todas las instancias ven el mismo contador;
     - cuando alguien se pasa, responde `429 Too Many Requests`.
   - En contra: hay un contenedor más que levantar y vigilar.

## Decisión

Elegimos la opción 3. Un `KeyResolver` toma el usuario del JWT como llave, así que el límite es por persona y no por dirección IP. En E2 empezamos con 10 fichas por segundo (`replenishRate`) y un máximo de 20 de golpe (`burstCapacity`), y los ajustamos con la prueba de carga de RNF-05.

Redis es solo del gateway. Ningún servicio lo usa.

## Consecuencias

- **Lo que ganamos:**
  - un usuario no puede dejar sin servicio a los demás;
  - el límite vale igual con una o con varias instancias del gateway.
- **Lo que cuesta:** un contenedor más en E2.
- **Si Redis se cae:** el gateway no puede contar las fichas y deja pasar las peticiones sin límite, que es lo que hace `RedisRateLimiter` por defecto cuando no puede hablar con Redis. Lo dejamos así a propósito: para esta carga, dejar pasar es menos grave que dejar a todos afuera. Mientras Redis esté caído no hay protección contra R05, así que hay que vigilarlo.

## Referencias

- Spring Cloud Gateway, "RequestRateLimiter GatewayFilter Factory", versión 5.1.0. Consultado el 26 de noviembre de 2026. https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/requestratelimiter-factory.html
