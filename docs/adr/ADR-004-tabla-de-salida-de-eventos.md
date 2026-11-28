# ADR-004: Tabla de salida para publicar eventos

- **Estado:** Aceptado
- **Fecha:** 26 de noviembre de 2026
- **Autores:** Erwin Bueno (equipo BBM)

## Contexto

Cronograma, Solicitudes y Evaluación cambian algo en su base y luego avisan por RabbitMQ: `FechaAsignada`, `EstadoCambiado` y `ActaFirmada`. Son dos pasos distintos: guardar en PostgreSQL y publicar en la cola. Ninguna transacción abarca los dos.

Si el servicio se cae entre un paso y el otro, pasa una de estas dos cosas:

- **Se guardó y no se avisó.** Por ejemplo, la solicitud cambió de estado, pero Notificaciones nunca envía el correo y Cronograma no la ve lista para programar.
- **Se avisó algo que no se guardó.** Por ejemplo, se envía el aviso de un acta firmada cuya transacción después falló.

Las dos cosas van contra lo que E1 decidió para los datos críticos (sección 9 y riesgo R02).

## Opciones consideradas

1. **Publicar justo después de guardar.**
   - A favor: es lo más simple.
   - En contra: tiene los dos problemas de arriba.
2. **Transacción distribuida (dos fases) entre PostgreSQL y RabbitMQ.**
   - A favor: los dos pasos quedan juntos.
   - En contra: es lenta y complicada. Además, si uno de los dos no responde, el servicio se queda bloqueado.
3. **Tabla de salida (*transactional outbox*).** El servicio guarda el cambio y el evento en la misma transacción de su base. Un proceso aparte lee esa tabla y publica en RabbitMQ.
   - A favor: si la transacción se guarda, el evento se publica tarde o temprano, y si falla, no queda ningún evento.
   - En contra: el evento puede salir más de una vez, y hay que vigilar la tabla.

## Decisión

Elegimos la opción 3 en los tres servicios que publican. Cada uno tiene una tabla `outbox` en su propia base, y el adaptador de eventos la revisa cada segundo.

Como un evento puede llegar dos veces, cada consumidor guarda el identificador de los eventos que ya procesó y descarta los repetidos. Si un mensaje falla tres veces, RabbitMQ lo manda a la cola de mensajes fallidos para revisarlo a mano.

## Consecuencias

- **Lo que ganamos:** la base y los eventos no se contradicen, aunque un servicio se caiga en el peor momento.
- **Lo que cuesta:**
  - una tabla más en tres bases;
  - un proceso que publica;
  - consumidores que aguanten mensajes repetidos.
- **Lo que hay que vigilar:**
  - Los avisos pueden llegar con algunos segundos de atraso. E1 ya lo aceptó para los avisos y el estado visible.
  - Hay que borrar las filas ya publicadas para que la tabla no crezca sin fin.

## Referencias

- C. Richardson, "Pattern: Transactional outbox", microservices.io. Consultado el 26 de noviembre de 2026. https://microservices.io/patterns/data/transactional-outbox.html
- RabbitMQ, "Dead Letter Exchanges", versión 4.4. Consultado el 26 de noviembre de 2026. https://www.rabbitmq.com/docs/dlx
