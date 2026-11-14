# Informe Pericial de Investigación Forense · Caso 07-OMEGA

- **Estudiante / Analista:** [Alberto Melchor Jiménez]
- **Fecha de emisión:** [2026-11-10]
- **Caso:** Sustracción de la Espada Omega en ÁgoraCraft
- **Fuente de auditoría:** Tabla `EscapeRoomMinecraft` (Amazon DynamoDB, región `us-east-1`)

---

## 1. Dictamen pericial

> Resume las conclusiones de tu investigación (máximo 120 palabras), identificando quién cometió el robo, cuándo ocurrió, cómo aprovechó el fallo del servidor y cuál fue el destino final del objeto.

Tras las consultas, se observa que el autor del robo de la Espada Omega fue la cuenta CreeperKing (P007). El robo se hizo a las 22:15:18 en la Cámara del Tesoro, aprovechando un pico de latencia del servidor a las 22:14:00. Despues del robo, le dióla espada a su cómplice, ShadowPixel (P009), quien la recibió a las 22:17:44 en el Bosque Oscuro. Finalmente, este ocultó el arma en la Mina Abandonada a las 22:20:10, su última ubicación.

---

## 2. Cronología forense probada

Registra al menos 5 eventos clave demostrados fehacientemente con consultas a DynamoDB (incluye marcas de tiempo ISO exactas al segundo):

| Hora exacta (ISO) | ID Cuenta | Alias | Acción / Evento | Zona | Objeto y detalles clave |
|---|---|---|---|---|---|
| `2026-11-02T22:09:00` | `P011` | AdminSol | `DEPOSITAR_OBJETO` | `CamaraTesoro` | `ESPADA_OMEGA` (custodia inicial) |
| `2026-11-02T22:15:18`|`P007` | CreeperKing | `RETIRAR_OBJETO` | `CamaraTesoro` | `ESPADA_OMEGA` (retiro del objeto) |
| `2026-11-02T22:17:40`|`P007` | CreeperKing | `TRANSFERIR_OBJETO` | `CamaraTesoro` | `ESPADA_OMEGA` (transferencia al 9) |
| `2026-11-02T22:17:44`|`P009` | ShadowPixel | `RECIBIR_OBJETO` | `BosqueOscuro` | `ESPADA_OMEGA` (recepción del objeto) |
| `2026-11-02T22:20:10`|`P009` | ShadowPixel | `OCULTAR_OBJETO` | `MinaAbandonada` | `ESPADA_OMEGA` (ocultación del objeto) |
| `2026-11-02T22:15:02`|`P007` | CreeperKing | `ABRIR_COFRE` | `CamaraTesoro` | `ESPADA_OMEGA` (aprovechamiento del fallo de desconexión) |
| `2026-11-02T22:14:00`| `P011` | AdminSol | `INCIDENCIA_RED` | `Castillo` | `PICO_LATENCIA_SERVIDOR` (error de red justo del administrador) |

---

## 3. Identificación de responsabilidades

- **Autor material del robo:** [CreeperKing P007]
- **Cómplice y receptador:** [ShadowPixel P009]
- **Momento exacto del robo físico:** [2026-11-02T22:15:18]
- **Momento oficial de denuncia y alarma:** [2026-11-02T22:25:00]
- **Última ubicación conocida del objeto:** [MinaAbandonada, 2026-11-02T22:20:10]

---

## 4. Distinción forense: Hechos observados vs. Inferencias

- **Hecho probado (con evidencia en registros):**
  El usuario `CreeperKing` (P007) retiró la `ESPADA_OMEGA` del `CamaraTesoro` a las `2026-11-02T22:15:18`, aprovechando un fallo de desconexión del administrador `AdminSol` (P011) que ocurrió a las `2026-11-02T22:14:00`.

- **Inferencia lógica razonable:**
  Es probable que `CreeperKing` y `ShadowPixel` sean la misma persona o que esten jugando desde la misma red, aunque no se puede saber al 100%.

- **Limitación técnica del dato:**
    La IP compartida puede ser utilizada por varios usuarios en una red pública o corporativa, lo que impide identificar al 100% si los usuarios son la misma persona o si estaban compinchados para hacer trampas aunque parece que si.

---

## 5. Análisis de eficiencia y Big Data en DynamoDB

1. **Operación de tipo Scan:**
   - ¿Qué consulta de tu investigación fue un `Scan`?
   La búsqueda de los jugadores que estuvieron en el castillo o la cámara del tesoro. 
   - *Consulta PartiQL:* `SELECT ...`
   SELECT * FROM "EscapeRoomMinecraft" WHERE zona = 'Castillo' OR zona = 'CamaraTesoro'
   - ¿Por qué el motor ejecutó un Scan y qué impacto tendría este patrón en una tabla con 500 millones de registros?
   El motor ejecuta un Scan porque el atributo zona no es la clave de partición (jugadorId) ni cuenta con un índice secundario

2. **Operación sobre Global Secondary Index (GSI):**
   - ¿Qué consulta utilizó el índice `PorObjeto`?
   El rastreo del ciclo de vida de la espada omega.
   - *Consulta PartiQL:* `SELECT ...`
   SELECT * FROM "EscapeRoomMinecraft"."PorObjeto" WHERE objeto = 'ESPADA_OMEGA'
   - ¿Qué ventaja técnica aportó la proyección `ALL` frente a consultar la tabla base?
    Al tener proyección ALL, el índice secundario almacena una copia exacta de todos los atributos de cada elemento (como jugadorId, zona, fechaHora, etc.) ordenados por la nueva clave de partición (objeto). La ventaja del ALL es que reduce la latencia de las consultas.