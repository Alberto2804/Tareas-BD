## 1. Definir el Problema y los Accesos

### 1.1 Escenario Elegido y Usuarios
- **Escenario:** Plataforma de streaming multimedia tipo Netflix. Coexisten películas (documento único) y series (agrupadas por temporadas y capítulos). Los usuarios exploran el catálogo, reproducen contenido y dejan valoraciones.
- **Usuarios del sistema:**
  - **Suscriptor (Cliente):** Navega por categorías, busca títulos o actores, reproduce episodios (generando historial de visualización), añade contenido a "Mi Lista" y emite valoraciones.
  - **Gestor de Contenido (Admin):** Da de alta nuevas películas/series, sube metadatos, desactiva contenido por caducidad de licencias.
  - **Sistema de Recomendación (Analítico):** Analiza qué géneros son los más vistos y mejor valorados para retroalimentar los carruseles de la portada.

### 1.2 Seis Preguntas de Negocio que la Base de Datos Debe Responder
1. ¿Qué películas del género 'Ciencia Ficción' están disponibles, ordenadas desde la más reciente a la más antigua?
2. ¿Qué títulos coinciden cuando un usuario escribe 'Matrix' o 'Keanu Reeves' en el buscador?
3. Al abrir la ficha de una serie, ¿cuáles son todas sus temporadas, episodios, sinopsis y duraciones correspondientes?
4. ¿Qué valoraciones (estrellas y reseñas) han dejado los usuarios sobre una película concreta?
5. ¿Cuál es el historial de visualización reciente de un perfil de usuario para permitirle "Seguir viendo"?
6. ¿Cuál es la puntuación media global agrupada por género y cuáles son los 5 contenidos mejor valorados de toda la plataforma?

### 1.3 Datos con Mayor Frecuencia de Lectura y Escritura
- **Lecturas masivas (aprox. 95% del tráfico total):**
  - Carga de los carruseles de la página de inicio (millones de lecturas de metadatos).
  - Resultados de búsqueda textual.
  - Lectura del documento de la serie/película al entrar en su ficha.
- **Escrituras transaccionales (aprox. 5% del tráfico):**
  - Guardar el "minuto de reproducción" o marcar un episodio como visto en el historial (inserciones constantes de baja latencia).
  - Insertar nuevas valoraciones.
  - Altas y bajas del catálogo por parte de administración.

### 1.4 Tabla de Patrones de Acceso
Diseñamos las colecciones según cómo las pantallas de la app pedirán los datos:

| ¿Qué hace el usuario en la App? | Pantalla / Componente Web | Colección | Cómo busca y ordena MongoDB | Paginación o Límite |
| :--- | :--- | :--- | :--- | :--- |
| **P1. Navega por género** | Carrusel "Sci-Fi" | `contenidos` | Filtra por `generos` y `tipo`. Ordena por `año_estreno`: -1. | Paginación con `skip` y `limit` (ej. 20 portadas). |
| **P2. Busca por texto** | Buscador superior | `contenidos` | Índice `$text` sobre `titulo` y `elenco`. | Primeros 20 resultados más relevantes. |
| **P3. Entra a una serie** | Ficha de Detalle | `contenidos` | Búsqueda por `_id`. Devuelve temporadas y capítulos embebidos. | Documento único (sin paginar, respuesta inmediata). |
| **P4. Lee reseñas** | Sección "Opiniones" | `valoraciones` | Filtra por `contenido_id`. Ordena por fecha: -1. | Paginación de 10 en 10. |
| **P5. Fila "Seguir viendo"** | Carrusel "Seguir viendo" | `visualizaciones` | Filtra por `usuario_id`. Ordena por fecha: -1. | Límite estricto de los últimos 10 vistos. |
| **P6. Dashboard Analítico** | Panel de Estadísticas | `contenidos` / `valoraciones` | Agregación con `$facet`: agrupa por género y ordena top. | Informe consolidado (un único objeto JSON). |

### 1.5 Requisitos de Seguridad, Privacidad, Disponibilidad y Crecimiento
- **Seguridad:** Conexiones cifradas TLS/SSL. Control de acceso basado en roles (RBAC) para separar a la API pública de los administradores.
- **Privacidad (RGPD):** Correos, nombres y tarjetas de crédito se alojan en la colección de usuarios y deben anonimizarse si los datos bajan a pre-producción. El historial de visualización es un dato de comportamiento sensible.
- **Disponibilidad:** Clúster Replica Set (mínimo 3 nodos) para que si un nodo cae en pleno estreno mundial (ej. nueva temporada de Stranger Things), el servicio no se interrumpa.
- **Crecimiento escalable:** El historial de reproducciones de un usuario puede ser infinito; por tanto, **nunca** se incrusta en el usuario, va a su propia colección para no romper el límite de 16 MB.

---

## 2. Diseñar las Colecciones

### 2.1 Colecciones y su Propósito
1. **`contenidos`:** Catálogo de películas y series. Las temporadas y episodios se guardan embebidos dentro del documento principal de la serie.
2. **`usuarios`:** Cuentas de suscriptores, información de facturación y matriz de perfiles (kids, adulto, etc.).
3. **`valoraciones`:** Reseñas y notas (1 a 5) dadas por los usuarios a los contenidos.
4. **`visualizaciones`:** Historial de reproducción inmutable. Cada vez que alguien ve algo, se inserta aquí.

### 2.2 Documentos de Ejemplo en Formato JSON/BSON

**- Contenido**
```json
{
  "_id": { "$oid": "650a10000000000000000001" },
  "titulo": "Stranger Things",
  "tipo": "serie",
  "generos": ["Ciencia Ficción", "Suspense"],
  "año_estreno": 2016,
  "activo": true,
  "clasificacion_edad": "16+",
  "elenco": [
    { "nombre": "Millie Bobby Brown", "rol": "Actriz principal" },
    { "nombre": "Winona Ryder", "rol": "Actriz de reparto" }
  ],
  "temporadas": [
    {
      "numero": 1,
      "episodios": [
        {
          "numero_episodio": 1,
          "titulo": "La desaparición de Will Byers",
          "duracion_minutos": 48,
          "sinopsis": "De camino a casa, Will ve algo aterrador..."
        },
        {
          "numero_episodio": 2,
          "titulo": "La loca de la calle Maple",
          "duracion_minutos": 55,
          "sinopsis": "Lucas, Mike y Dustin intentan hablar con la niña..."
        }
      ]
    }
  ],
  "fecha_alta": { "$date": "2016-07-15T00:00:00Z" }
}
```
- Usuario (Suscriptor)
```json
{
  "_id": { "$oid": "650a20000000000000000002" },
  "email": "laura.gomez@email.com",
  "nombre_cuenta": "Familia Gómez",
  "plan": "premium",
  "activo": true,
  "mi_lista": [
    { "$oid": "650a10000000000000000001" }
  ]
}
```
- Valoración (Review)
```json
{
  "_id": { "$oid": "650a30000000000000000003" },
  "contenido_id": { "$oid": "650a10000000000000000001" },
  "usuario_id": { "$oid": "650a20000000000000000002" },
  "puntuacion": 5,
  "comentario": "Una de las mejores series que he visto. Nostalgia pura.",
  "fecha": { "$date": "2023-11-20T20:15:00Z" }
}
```
- Visualización (Historial)
```json
{
  "_id": { "$oid": "650a40000000000000000004" },
  "usuario_id": { "$oid": "650a20000000000000000002" },
  "contenido_id": { "$oid": "650a10000000000000000001" },
  "episodio_visto": { "temporada": 1, "numero_episodio": 1 },
  "porcentaje_completado": 100,
  "fecha_visualizacion": { "$date": "2024-01-05T22:30:00Z" }
}
```

### 2.3 Justificación de Incrustación frente a Referencia
- **Temporadas y Episodios (Incrustadas - Embedding):**
  - Al abrir la ficha de una serie en la App, el usuario necesita ver inmediatamente la lista de capítulos para darle al "Play".
  - La cardinalidad es limitada y predecible (una serie rara vez supera los 300 capítulos). Todos los capítulos caben de sobra en los 16 MB. Permite cargar la pantalla completa con una única lectura a disco (*single seek*).
- **Historial de Visualizaciones y Valoraciones (Referenciadas - Referencing):**
  - Un usuario que usa la plataforma 4 años seguidos tendrá miles de eventos de visualización. Si se embebieran en su perfil, el documento mutaría y crecería constantemente, fragmentándose en el disco y volviendo lenta la carga de su simple login.
  - Se modelan en colecciones separadas (*Unbounded arrays evitados*).

### 2.4 Estrategia para IDs, Fechas, Estados y Campos Opcionales
- **Identificadores:** `ObjectId` autogenerado por MongoDB.
- **Fechas:** Formato BSON Date UTC (imprescindible para analítica temporal de estrenos).
- **Estados:** Uso de enumeraciones fijas (*enum*). Por ejemplo, el campo `tipo` solo admite `"pelicula"` o `"serie"`.
- **Campos opcionales:** Si un contenido es de tipo `"pelicula"`, simplemente **no se incluye** el array de `temporadas`. MongoDB maneja el polimorfismo de forma natural sin celdas "NULL".

### 2.5 Límites del Modelo y Antipatrones Evitados
1. **Evitar Arrays Infinitos (Unbounded Arrays):** Historial y reseñas están fuera de los documentos principales.
2. **Duplicación justificada:** La colección de contenidos puede tener pequeñas redundancias temporales con caché en Redis para portadas, pero en MongoDB es la fuente de la verdad (Source of Truth).
3. **Consistencia eventual:** Actualizar la puntuación media de una película se hace mediante procesos asíncronos nocturnos, no restando rendimiento transaccional al momento de guardar la reseña.


## 3. Implementar Validación e Índices

### 3.1 Creación de Colecciones con `$jsonSchema`
Aseguramos la calidad del catálogo para que no entre basura a la base de datos:

```json
db.createCollection("contenidos", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["titulo", "tipo", "generos", "activo"],
      properties: {
        titulo: { bsonType: "string" },
        tipo: { enum: ["pelicula", "serie"] },
        generos: {
          bsonType: "array",
          minItems: 1,
          items: { bsonType: "string" }
        },
        año_estreno: { bsonType: "int", minimum: 1900 },
        activo: { bsonType: "bool" }
      }
    }
  }
});

db.createCollection("valoraciones", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["contenido_id", "usuario_id", "puntuacion", "fecha"],
      properties: {
        contenido_id: { bsonType: "objectId" },
        usuario_id: { bsonType: "objectId" },
        puntuacion: { bsonType: "int", minimum: 1, maximum: 5 } // Restricción de rango estricta
      }
    }
  }
});

db.createCollection("visualizaciones", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["usuario_id", "contenido_id", "porcentaje_completado", "fecha_visualizacion"],
      properties: {
        usuario_id: { bsonType: "objectId" },
        contenido_id: { bsonType: "objectId" },
        porcentaje_completado: { bsonType: "int", minimum: 0, maximum: 100 }
      }
    }
  }
});
```

Prueba de Rechazo Provocada
```json
db.valoraciones.insertOne({
  contenido_id: ObjectId("650a10000000000000000001"),
  usuario_id: ObjectId("650a20000000000000000002"),
  puntuacion: 8, // error porque es mayor que 5
  fecha: new Date()
});
```

### 3.2 y 3.3 Creación de los Índices

```json
db.contenidos.createIndex(
  { tipo: 1, generos: 1, año_estreno: -1 },
  { name: "idx_contenidos_tipo_genero_año" }
);

db.contenidos.createIndex(
  { titulo: "text", "elenco.nombre": "text" },
  { name: "idx_contenidos_texto", default_language: "spanish" }
);

db.visualizaciones.createIndex(
  { usuario_id: 1, fecha_visualizacion: -1 },
  { name: "idx_visualizaciones_usuario_fecha" }
);
```
### 3.4 Justificación de los Índices y Coste de Mantenimiento
- **`idx_contenidos_tipo_genero_año`:** Sigue estrictamente ESR. Filtra por igualdad en `tipo` y array multikey de `generos`, para luego entregar los datos ya ordenados por `año_estreno` descendente. Coste de escritura marginal porque el catálogo se actualiza poco, pero el rendimiento de lectura mejora exponencialmente.
- **`idx_contenidos_texto`:** Índice invertido que permite buscar fragmentos de texto en títulos y actores. Coste de almacenamiento mayor, pero evita cargar librerías externas de búsqueda para necesidades básicas.
- **`idx_visualizaciones_usuario_fecha`:** Crucial. La colección de historial recibe millones de inserciones diarias (alto coste de escritura), pero este índice es obligatorio porque cada vez que un usuario abre la app, se lee su historial ordenado por fecha.

### 3.5 Evidencia de Rendimiento con `explain("executionStats")`
Evaluamos la consulta de un carrusel ("Películas de Drama ordenadas de más nuevas a viejas"):

```json
db.contenidos.find({
  tipo: "pelicula",
  generos: "Drama"
}).sort({ año_estreno: -1 }).explain("executionStats");
```

| Métrica | Antes del Índice | Después del Índice |
| :--- | :--- | :--- |
| Etapa (stage) | `COLLSCAN` + `SORT` | `IXSCAN` + `FETCH` (Datos ya ordenados) |
| Docs examinados | 100% de la colección | Exactamente el `limit` solicitado |
| Tiempo respuesta | Crece cuantas mas películas | 0 - 1 ms |

---

## 4. Resolver Consultas y Agregación Compleja

### 4.1 Inserción, Actualización Parcial y Desactivación Lógica (CRUD)

```json
db.contenidos.insertOne({
  titulo: "Dune: Parte Dos",
  tipo: "pelicula",
  generos: ["Ciencia Ficción", "Aventura"],
  año_estreno: 2024,
  activo: true
});

db.contenidos.updateOne(
  { titulo: "Dune: Parte Dos" },
  { $set: { clasificacion_edad: "12+" } }
);

db.contenidos.updateOne(
  { titulo: "Dune: Parte Dos" },
  { $set: { activo: false } }
);
```

### 4.2 Filtros Combinados, Ordenación y Paginación Estable
Carrusel principal: mostrar 2 películas de Ciencia Ficción por página.

```json
db.contenidos.find(
  { activo: true, tipo: "pelicula", generos: "Ciencia Ficción" },
  { titulo: 1, año_estreno: 1, generos: 1 }
)
.sort({ año_estreno: -1, _id: 1 })
.skip(0)
.limit(2);
```

### 4.3 Consulta con Referencia Mediante `$lookup`
Al abrir una película, mostramos su información base y le unimos dinámicamente sus valoraciones:

```json
db.contenidos.aggregate([
  { $match: { titulo: "Stranger Things" } },
  {
    $lookup: {
      from: "valoraciones",
      localField: "_id",
      foreignField: "contenido_id",
      as: "resumen_valoraciones"
    }
  },
  {
    $project: {
      titulo: 1,
      total_reviews: { $size: "$resumen_valoraciones" },
      puntuaciones: "$resumen_valoraciones.puntuacion" 
    }
  }
]);
```

### 4.4 Agregación Compleja de 4+ Etapas con `$facet`
Dashboard de Inteligencia de Negocio para los directivos:
1. `$match`: Filtra solo contenidos activos.
2. `$unwind`: Desempaqueta el array de géneros (ya que un contenido puede tener varios).
3. `$facet`: Divide la tubería en dos análisis paralelos:
   - *Rama 1 (conteo_por_genero)*: Usa `$group` para contar cuántos contenidos hay de cada género y los ordena.
   - *Rama 2 (ultimos_estrenos)*: Proyecta los 3 últimos títulos ingresados a la plataforma.

```json
db.contenidos.aggregate([
  { $match: { activo: true } },
  
  { $unwind: "$generos" },
  
  {
    $facet: {
      conteo_por_genero: [
        { 
          $group: { 
            _id: "$generos", 
            cantidad_titulos: { $sum: 1 } 
          } 
        },
        { $sort: { cantidad_titulos: -1 } }
      ],
      ultimos_estrenos: [
        { $sort: { año_estreno: -1 } },
        { $limit: 3 },
        { 
          $project: { 
            _id: 0, 
            titulo: 1, 
            genero_evaluado: "$generos",
            año_estreno: 1 
          } 
        }
      ]
    }
  }
]);
```

### 4.5 Análisis de Escalabilidad al Crecer los Datos
- **Coste de `$unwind` + `$group`:** A medida que el catálogo crezca (ej. 100,000 títulos), desempaquetar arreglos en memoria puede ser pesado. Si este Dashboard se consulta a menudo, se requerirá pre-calcular estos totales en una colección auxiliar (`estadisticas_catalogo`) mediante *Change Streams* o procesos cron, evitando calcular al vuelo con agregaciones masivas.
- **Eficiencia del `$facet`:** Reduce el tiempo de red al procesar múltiples informes sobre el mismo conjunto de datos base en un solo viaje al servidor de base de datos.

---

## 5. Copias de Seguridad, Seguridad y Límites

### 5.1 Procedimiento de Copia y Restauración con mongodump / mongorestore
Ejecutado desde la terminal del SO para backup diario:

```bash
# Backup comprimido de la base de datos de streaming
mongodump --uri="mongodb+srv://cluster.xxxx.mongodb.net/streaming_db" --username amelchorj01 --gzip --out=/backups/netflix

# Restauración en entorno de desarrollo (limpiando datos previos)
mongorestore --uri="mongodb://localhost:27017/streaming_db_dev" --gzip --drop --dir=/backups/netflix/streaming_db
```

### 5.2 Usuarios, Roles y Permisos Mínimos (RBAC)
- **Rol de Microservicio API (`api_backend`):** Privilegio `readWrite` exclusivo sobre la base de datos `streaming_db`. No puede modificar índices ni crear usuarios.
- **Rol Analítico (`data_scientist`):** Privilegio `read` (Solo lectura) para lanzar operaciones agregadas complejas sin riesgo de corromper o borrar información productiva.

### 5.3 Datos a Cifrar, Anonimizar o Excluir en Pruebas
- **Excluir:** La colección `visualizaciones` productiva no debe volcarse entera a desarrollo (pesa demasiado). Solo se debe exportar una pequeña muestra.
- **Anonimizar:** Antes del volcado, los campos `email` de la colección `usuarios` deben ser enmascarados o reemplazados (ej. `user123@test.local`) y los datos de tarjetas o facturación eliminados por completo (Cumplimiento PCI-DSS y RGPD).

### 5.4 Situaciones donde MongoDB NO es la Mejor Opción
1. **Transcodificación y Almacenamiento de Video:** MongoDB puede almacenar archivos en GridFS, pero es pésimo para emitir video en streaming a millones de usuarios en tiempo real. Los MP4/HLS deben ir en un almacenamiento de objetos (Amazon S3) apoyado por una CDN (Cloudflare).
2. **Motor de Facturación y Cargos Bancarios (Cobro de suscripciones):** Las renovaciones mensuales involucran bloqueos interbancarios, control férreo de transacciones ACID multipaso e históricos contables rígidos. Un RDBMS tradicional (ej. PostgreSQL) es mucho más seguro para el *core* financiero.

### 5.5 Política de Retención y Archivado Histórico
- **Visualizaciones Completadas:** Se conservan "en caliente" en MongoDB los últimos 6 meses para alimentar los motores de recomendación inmediatos. Las visualizaciones más antiguas se exportan a un *Data Lake* (Cold Storage) para analítica de Big Data a largo plazo y se eliminan del clúster de MongoDB para ahorrar costes de RAM y Disco.
- **Cuentas canceladas:** Mediante un borrado lógico (`activo: false`). Si el usuario solicita el "Derecho al olvido", se ejecuta un script que borra físicamente su documento en `usuarios` y anonimiza sus `valoraciones` (dejándolas asociadas a un "Usuario Anónimo" para no alterar las estadísticas globales).