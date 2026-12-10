# Plan para cubrir los 20 RF del informe

El informe del curso (`proyecto_diseno_productos_v4.docx`) toma como MVP los **20 requerimientos funcionales de la v3.1** (RF01 a RF20). La app implementa hoy los 14 RF del `README.md`, que agrupan las funciones de otra manera. Este plan indica qué falta para que la app cubra los 20 RF del informe y en qué orden hacerlo.

El `README.md` no cambia: sigue con sus 14 RF. Aquí se usa la numeración del informe, con su equivalente en el README.

## 1. Cobertura actual

| RF del informe | Equivalente en el README | Estado | Qué falta |
| --- | --- | --- | --- |
| RF01 Registro de usuarios | RF-02 | Cubierto | — |
| RF02 Verificación de usuario | RF-01 (OTP en el primer login) | Cubierto | — |
| RF03 Gestión de perfil | RF-14 | Cubierto | Foto de perfil: depende de `POST /files` |
| RF04 Registro de vehículo | RF-02, RF-14 | Cubierto | Fotos del vehículo y del SOAT: dependen de `POST /files` |
| RF05 Registro de rutas | RF-05 | Cubierto | — |
| RF06 Gestión de asientos | RF-04, RF-05 | Parcial | Que el conductor cierre las plazas restantes de un viaje publicado |
| RF07 Puntos de encuentro y descenso | RF-05 (paradas referenciales) | Cubierto | — |
| RF08 Condiciones del viaje | RF-05 | Parcial | Desvío máximo aceptado (5 a 10 min) al publicar, visible antes de reservar |
| RF09 Búsqueda de rutas | RF-03 | Parcial | Búsqueda por origen y fecha; conectar los filtros del dashboard con `GET /rides` |
| RF10 Identificación de rutas compatibles | — | No implementado | Puntaje de compatibilidad (sección 3) |
| RF11 Recomendación inteligente | — | No implementado | Recomendación con MongoDB y un LLM (sección 3) |
| RF12 Visualización del viaje | RF-03 | Cubierto | — |
| RF13 Reserva de asiento | RF-04 | Cubierto | — |
| RF14 Cancelación | RF-06 | Cubierto | — |
| RF15 Calificación | RF-10 | Cubierto | — |
| RF16 Gestión de créditos | RF-11, RF-12 | Cubierto | — |
| RF17 Notificaciones | RF-13 | Cubierto | «Recordatorio de salida»: depende del job de RF-08 |
| RF18 Gestión de incidencias | — | No implementado | Compartir viaje, botón de emergencia y reporte de incidencias |
| RF19 Gestión administrativa | — | No implementado | App de administración (sección 4) |
| RF20 Reportes | — | No implementado | App de administración (sección 4) |

Resumen: 12 RF cubiertos, 3 parciales y 5 sin implementar. RF-07 (iniciar y finalizar), RF-08 (job programado) y RF-09 (historial) del README existen en la app, pero no tienen un RF propio en el informe.

## 2. Decisiones tomadas

- Los 20 RF son el MVP.
- El panel administrativo (RF19 y RF20) es **otra app, con su propio frontend y su propia API**, conectada al **mismo clúster de MongoDB Atlas**. No se agrega a la app móvil.
- Los administradores son usuarios de `usuarios` con el rol `ADMIN` en el arreglo `roles`, que ya admite varios roles.
- El botón de emergencia (RF18) **solo llama al 105**. No envía avisos ni crea incidencias automáticamente.
- RF11 todavía no se implementa. Su técnica queda documentada en la sección 3: geolocalización de MongoDB combinada con la API de Claude (Anthropic).
- La ubicación del pasajero para RF10 y RF11 sale de la **configuración de su cuenta**: la dirección de domicilio (`direccion_residencia.ubicacion`) y la dirección de su sede (`sedes.ubicacion`). No se usa el GPS del celular.

## 3. Técnica para RF10 y RF11

### 3.1 Datos e índice

Cada documento de `viajes` ya guarda `origen.ubicacion`, `destino.ubicacion` y `paradas[].ubicacion` como puntos GeoJSON (`[longitud, latitud]`). Se agrega un campo derivado que junta los puntos donde el pasajero puede subir, y se indexa:

```json
"puntos_recojo": { "type": "MultiPoint", "coordinates": [[-79.0353, -8.0975], [-79.0389, -8.0851]] }
```

```js
db.viajes.createIndex({ puntos_recojo: "2dsphere" })
```

`puntos_recojo` se calcula al publicar el viaje a partir del origen y las paradas. No se edita aparte.

### 3.2 RF10: rutas compatibles

Los dos extremos del trayecto del pasajero salen de su cuenta, según el sentido del viaje:

| Sentido del viaje | Dónde sube el pasajero | Adónde va |
| --- | --- | --- |
| `IDA_UNIVERSIDAD` | Cerca de su domicilio (`direccion_residencia.ubicacion`) | Su sede (`sedes.ubicacion`) |
| `REGRESO_CASA` | Su sede | Cerca de su domicilio |

El pasajero solo elige el sentido y la hora. Una agregación con `$geoNear` trae los viajes con un punto de recojo cercano al punto de subida y calcula un puntaje:

```js
db.viajes.aggregate([
  { $geoNear: {
      near: { type: "Point", coordinates: [lngPasajero, latPasajero] },
      key: "puntos_recojo",
      distanceField: "distancia_recojo_m",
      maxDistance: radioRecojoM,              // parámetro en la colección app, p. ej. 800 m
      query: {
        estado: "PUBLICADO",
        sentido: sentidoPedido,
        fecha_salida: { $gte: horaMin, $lte: horaMax },   // ventana alrededor de la hora pedida
        plazas_disponibles: { $gte: plazasPedidas }
      }
  } },
  { $match: { "destino.ubicacion": { $geoWithin: {
      $centerSphere: [[lngDestino, latDestino], radioDestinoM / 6378100] } } } },
  { $addFields: { puntaje: { $add: [
      { $multiply: [0.5, { $subtract: [1, { $divide: ["$distancia_recojo_m", radioRecojoM] }] }] },
      { $multiply: [0.3, /* cercanía de la hora de salida a la hora pedida, de 0 a 1 */ ] },
      { $multiply: [0.2, /* calificación del conductor normalizada, de 0 a 1 */ ] }
  ] } } },
  { $sort: { puntaje: -1 } },
  { $limit: 20 }
])
```

El viaje se muestra como «Compatible» en P06 cuando su puntaje supera un umbral configurable. Los pesos, los radios y el umbral viven en la colección `app`, para ajustarlos sin desplegar.

### 3.3 RF11: recomendación con LLM

1. **Candidatos:** los 10 mejores viajes de RF10, en los dos sentidos, a partir del domicilio y la sede del pasajero.
2. **Hábitos:** una agregación sobre las reservas completadas del pasajero obtiene sus sentidos, horas de salida y conductores más frecuentes, y los puntos de recojo que más usa (con `$geoNear` desde su domicilio).
3. **LLM:** el backend envía a Claude un JSON compacto con los candidatos (id, distancia al punto de recojo, hora, precio, plazas, calificación del conductor y si el vehículo es apto) y el resumen de hábitos. Pide de vuelta un JSON con los ids ordenados y una razón corta para cada uno, por ejemplo «Sale cerca de tu casa a la hora en que sueles ir a clases».
4. **Respuesta:** la app muestra «Recomendados para ti» con esa razón.
5. **Respaldo:** si la llamada falla o tarda más de un límite (p. ej. 5 s), se usa el orden por puntaje de RF10. La respuesta se guarda en caché por pasajero unos minutos para controlar el costo.

Privacidad: a Claude no se envían nombres, correos, documentos, direcciones ni la necesidad de asistencia, que es un dato sensible (Ley 29733). Solo viajan distancias, horas, precios, calificaciones y si el vehículo es apto.

#### Integración con la API de Claude

- **Cuenta y pago:** la API se paga con créditos prepagados desde la consola de Anthropic (Claude Console): se recarga un monto y se consume hasta agotarse, como el plan prepago que usaban con ChatGPT. La recarga automática es opcional y se puede dejar apagada.
- **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`), 4 USD por millón de tokens de entrada y 20 USD por millón de salida. Cada recomendación envía unos 2 000 tokens y recibe unos 300, es decir, unos 0,014 USD por llamada sin contar el razonamiento interno del modelo, que también se cobra como salida. La caché por pasajero (punto 5) reduce el número de llamadas.
- **SDK:** el backend es Java (Spring Boot), así que se usa el SDK oficial de Java (`com.anthropic`). La clave va en la variable de entorno `ANTHROPIC_API_KEY` del servidor, nunca en el frontend.
- **Respuesta en JSON:** con salidas estructuradas (`output_config.format` con un esquema JSON), la respuesta siempre trae los ids y las razones con el formato esperado.
- **Esfuerzo:** `output_config.effort` en `low`, porque ordenar 10 candidatos es una tarea simple y un esfuerzo menor responde más rápido y cuesta menos.
- **Rechazos:** si la respuesta llega con `stop_reason: "refusal"`, se usa el orden por puntaje, igual que ante un error.

La implementación se escribe en la fase 16 con la documentación del SDK de Java a la vista. Este plan no fija los nombres de clases ni de métodos.

## 4. App de administración (RF19 y RF20)

Es una app aparte, con frontend web y API propios, conectada al mismo clúster de MongoDB Atlas que la app móvil. Solo entran los usuarios con el rol `ADMIN` en `roles`. Cubre:

- **RF19:** consultar usuarios, viajes y reservas; atender incidencias (RF18); suspender o bloquear cuentas; pagar o rechazar retiros, que hoy hace un operador en la base de datos; y editar los parámetros de la colección `app`.
- **RF20:** reportes por periodo de usuarios registrados, viajes, reservas, cancelaciones, incidencias y créditos movidos, calculados con agregaciones de MongoDB.

Como las dos API escriben en la misma base, la API de administración debe respetar las mismas reglas de negocio. Por ejemplo, al rechazar un retiro solo marca el estado `RECHAZADO` y deja que el job de la app móvil devuelva los créditos (RN-42); no los devuelve por su cuenta. Cada API usa su propio usuario de base de datos, con permisos solo sobre las colecciones que necesita.

## 5. Fases

Continúan la numeración del plan del README (fases 1 a 11). Antes conviene cerrar la fase 10 (job de RF-08) y `POST /files`, porque RF03, RF04 y RF17 dependen de ellos. Cada fase de la app móvil sigue el flujo habitual: diseño con la skill `diseno-stitch`, contrato en `docs/openapi.yaml` e implementación con `implementar-pantalla`.

| Fase | RF del informe | Alcance | Semanas |
| --- | --- | --- | --- |
| 12. Cierre de parciales | RF06, RF08, RF09 | Cerrar plazas restantes; desvío máximo al publicar y en el detalle; búsqueda por origen y fecha; filtros del dashboard conectados a `GET /rides` | 1 |
| 13. Rutas compatibles | RF10 | Campo `puntos_recojo` e índice `2dsphere`; endpoint de búsqueda por compatibilidad; distintivo «Compatible» y orden por puntaje en P06 | 1–2 |
| 14. Seguridad | RF18 | Enlace temporal de solo lectura para compartir el viaje; botón de emergencia que llama al 105 (`tel:105`); formulario de reporte de incidencias y colección `incidencias` | 1–2 |
| 15. App de administración | RF19, RF20 | Proyecto nuevo (frontend y backend), acceso de administradores, gestión de usuarios, viajes, incidencias, retiros y parámetros, y reportes por periodo | 3 |
| 16. Recomendación | RF11 | Agregación de hábitos, integración con la API del LLM, caché y respaldo por puntaje; sección «Recomendados para ti» | 2 |

RF11 va al final porque depende del puntaje de RF10 y necesita historial de reservas para que la recomendación aporte algo.

## 6. Preguntas abiertas

1. **Monto inicial de créditos de la API de Claude** para las pruebas de RF11, y quién administra la cuenta en la consola de Anthropic.
2. **Usuarios sin domicilio registrado:** `direccion_residencia` puede faltar en cuentas antiguas. ¿Se les pide completarla antes de usar la búsqueda por compatibilidad, o se usa solo el filtro por sede?
