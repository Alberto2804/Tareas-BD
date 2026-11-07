## 1. Definir el problema y los actores
### 1.1 Escenario
El escenario elegido es la Red de adopción de mascotas.

### 1.2 Actores

- Adoptante: Busca animales compatibles con su estilo de vida y su casa.

- Protectora: Entidad que rescata al animal y  lo da en adopción.

- Casa de Acogida: Voluntarios que alojan al animal hasta que encuentren adoptante.

- Motor de Matchmaking: Cruza requisitos de animales con capacidades de adoptantes/acogidas.

### 1.3 Preguntas de negocio (8)
1. ¿Qué animales de una especie están actualmente en una casa de acogida?

2. ¿Qué animales son compatibles con un adoptante (tipo de casa, otros animales , etc)?

3. ¿Qué casas de acogida alojan animales de una protectora determinada que aún no tienen solicitud de adopción?

4. ¿Qué protectoras comparten casas de acogida?.

5. ¿Cuál es la ruta más corta de un animal desde que lo rescata una protectora hasta su adoptante final, pasando por casas de acogida?

6. ¿Cómo registrar que un adoptante ha presentado una solicitud por un animal incrementando su contador con Merge y Set?

### 1.4 Datos con Mayor Frecuencia de Lectura y Escritura

- Lecturas en caliente (90%): Búsqueda de animales aplicando filtros de compatibilidad y visualización de perfiles.

- Escrituras (10%): Registro de nuevos animales, creación de perfiles de usuario y actualización de estados de adopción.

### 1.5 Requisitos de Seguridad, Privacidad y Disponibilidad
- Seguridad: Conexiones cifradas mediante TLS 1.3 con protocolo Bolt (bolt+s:// o neo4j+s://). Cuentas de servicio diferenciadas para la API móvil y los administradores.

- Privacidad (RGPD): Los usuarios pueden configurar su perfil como privado u ocultar su actividad. La baja de un usuario aplica DETACH DELETE eliminando sus preferencias personales.

- Disponibilidad: Clúster de Neo4j en alta disponibilidad con replicación Raft, garantizando que el streaming no sufra interrupciones si cae una instancia de lectura.

## 2. Diseñar el grafo de nodos y relaciones

![Texto alternativo](image.png)

### 2.1 Etiquetas de Nodos y Tipos de Relaciones

1. Etiquetas de Nodos (Labels):

    - :Animal: Animales rescatados en adopción (id, nombre, especie, edad).

    - :Protectora: Entidades legales que rescatan a los animales (id, nombre, ciudad).

    - :CasaAcogida: Voluntarios que alojan temporalmente al animal (id, responsable, plazas).

    - :Adoptante: Personas o familias interesadas en adoptar (id, nombre, ciudad).

    - :Caracteristica: Requisitos o condiciones del entorno de convivencia (id, nombre).

2. Tipos de Relaciones (Relationships):
    - (:Protectora)-[:RESCATA {fecha: "2026-09-01"}]->(:Animal)

    - (:CasaAcogida)-[:ACOGE_A {desde: "2026-09-05", hasta: "2026-10-01"}]->(:Animal)

    - (:Adoptante)-[:SOLICITA {estado: "Evaluacion", fecha: "2026-10-15"}]->(:Animal)

    - (:CasaAcogida)-[:COLABORA_CON]->(:Protectora)

    - (:Animal)-[:REQUIERE]->(:Caracteristica)

    - (:Adoptante)-[:POSEE]->(:Caracteristica)

### 2.2 Nodos y Relaciones de Ejemplo en Cypher

Animales y protectoras
``` json
CREATE (p1:Protectora {
  id: "PRO-01",
  nombre: "Refugio Esperanza",
  ciudad: "Madrid"
})
CREATE (a1:Animal {
  id: "ANI-01",
  nombre: "Toby",
  especie: "Perro",
  edad: 3
})

CREATE (p1)-[:RESCATA {fecha: "2026-09-01"}]->(a1);
```

Características
``` json
CREATE (c1:Caracteristica {id: "CAR-01", nombre: "Jardín necesario"})
CREATE (c2:Caracteristica {id: "CAR-02", nombre: "Apto para gatos"})

CREATE (a1)-[:REQUIERE]->(c1)
CREATE (a1)-[:REQUIERE]->(c2);
```
Casa de Acogida
``` json
CREATE (ca1:CasaAcogida {id: "ACO-01", responsable: "Ana M.", plazas: 2})
CREATE (ad1:Adoptante {id: "ADO-01", nombre: "Miguel T.", ciudad: "Madrid"})

CREATE (ca1)-[:ACOGE_A {desde: "2026-09-05"}]->(a1)
CREATE (ca1)-[:COLABORA_CON]->(p1)

CREATE (ad1)-[:POSEE]->(c1)
CREATE (ad1)-[:POSEE]->(c2)
CREATE (ad1)-[:SOLICITA {estado: "Evaluacion", fecha: "2026-10-15"}]->(a1);
```
### 2.3 Justificación Técnica frente a SQL y Documentos

- Frente al modelo relacional (SQL): En una base relacional, responder a la pregunta «¿qué animales cumplen con todas las características de convivencia que tiene este adoptante?» requiere cruzar 5 tablas. En Neo4j, al localizar al Adoptante, el motor simplemente hace un salto físico hacia sus Características y de ahí baja directamente a los Animales compatibles en milisegundos.

- Frente al modelo documental (MongoDB): Si modeláramos características como "necesita jardín" dentro de cada documento de animal, exige recorrer todos los documentos de animales o usar etapas $unwind con $lookup, perdiendo toda la velocidad de lectura.

### 2.4 Estrategia de Identificadores y Propiedades en Relaciones

- Identificadores unívocos: Códigos legibles de negocio (id: "ANI-01", id: "PRO-01"), respaldados por restricciones de unicidad.

- Propiedades en las relaciones [:SOLICITA] y [:ACOGE_A]: Las relaciones guardan temporalidad y el estado del trámite. Esto evita crear tablas intermedias innecesarias.

## 3. Implementar Restricciones, Índices y Carga

## 3.1 Creación de Restricciones de Unicidad

