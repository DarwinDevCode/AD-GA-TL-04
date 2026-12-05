# AD-GA-TL-04 — Taller de diseño y documentación del API REST con OpenAPI 3

Repositorio de la actividad **GA-TL-04** de la asignatura **Aplicaciones Distribuidas** (Carrera de Software, Universidad Técnica Estatal de Quevedo). Contiene el contrato OpenAPI, la colección de Postman y el documento de diseño del API REST del servicio de **Postulaciones** del proyecto fin de curso (PFC).

| Dato | Valor |
|---|---|
| Nivel y paralelo | 7.º nivel, paralelo B |
| Periodo académico | Octubre de 2026 – febrero de 2027 |
| Docente | GUERRERO ULLOA GLEISTON CICERON |
| Modalidad | Individual |
| Estudiante | SÁNCHEZ VERA DARWIN JOEL |
| PFC | Sistema de Gestión de Ayudantías de Cátedra (SGAC) |
| Repositorio del PFC | [DarwinDevCode/AD_TA-PFC-E1](https://github.com/DarwinDevCode/AD_TA-PFC-E1) |

## Servicio documentado

El SGAC está dividido en cinco servicios: Postulaciones, Elegibilidad, Evaluación, Seguimiento y Notificaciones. Documenté **Postulaciones** porque atiende el proceso central del sistema: publicar convocatorias, recibir las postulaciones de los estudiantes, revisar sus documentos y consultar su estado (RF-01, RF-02, RF-04 y RF-05a). Los clientes no llaman al servicio directamente, sino al API Gateway del proyecto, que valida el token y reenvía cada petición al servicio que corresponde.

## Contenido del repositorio

```
docs/
├── api/
│   ├── openapi.yaml                    Contrato OpenAPI 3.0.3 del servicio de Postulaciones
│   ├── postman_collection.json         Colección de Postman (formato v2.1)
│   ├── postman_environment.json        Entorno de Postman con las variables baseUrl y token
│   └── evidencia-swagger-editor.png    Captura de la validación en Swagger Editor
├── GA-TL-04-diseno-api-rest.tex        Documento de diseño (fuente LaTeX)
├── GA-TL-04-diseno-api-rest.pdf        Documento de diseño compilado (2 páginas)
├── GA-TL-04-entrega-sga.tex            Hoja de entrega para el SGA (fuente LaTeX)
└── GA-TL-04-entrega-sga.pdf            Hoja de entrega para el SGA (1 página)
```

## Endpoints

Todas las rutas usan el prefijo de versión `/api/v1` y requieren un token JWT.

| Método | Ruta | Qué permite hacer | RF |
|---|---|---|---|
| GET | `/api/v1/convocatorias` | Listar convocatorias (paginado) | RF-01 |
| POST | `/api/v1/convocatorias` | Publicar una convocatoria | RF-01 |
| GET | `/api/v1/convocatorias/{convocatoriaId}` | Consultar requisitos y plazo de una convocatoria | RF-01 |
| GET | `/api/v1/convocatorias/{convocatoriaId}/postulaciones` | Listar postulaciones para revisar sus documentos (paginado) | RF-04 |
| POST | `/api/v1/postulaciones` | Enviar una postulación con sus documentos | RF-02 |
| GET | `/api/v1/postulaciones/{postulacionId}` | Consultar estado, validación y observaciones | RF-05a, RF-04 |
| PUT | `/api/v1/postulaciones/{postulacionId}/documentos/{documentoId}/revision` | Aprobar u observar un documento | RF-04 |

Principales decisiones de diseño (se justifican en el [documento de diseño](docs/GA-TL-04-diseno-api-rest.pdf)):

- Recursos con sustantivos en plural y subrecursos cuando un recurso depende de otro; no hay verbos en las rutas.
- GET para consultar, POST para crear y PUT para registrar la revisión de un documento.
- Respuestas 200, 201 (con cabecera `Location`), 400, 401, 404 y 500, además de 403, 409, 422, 429 y 503, que el proyecto ya devuelve.
- Un único formato de error, el esquema `Problema` basado en RFC 9457 (`application/problem+json`).
- Paginación con `page` (desde 0) y `size` (20 por defecto, 100 como máximo).
- Autenticación Bearer JWT con tokens emitidos por Keycloak (realm `sgac`).

## Cómo revisar el contrato

1. Abrir [Swagger Editor](https://editor.swagger.io).
2. Importar `docs/api/openapi.yaml` desde **File → Import file**, o pegar su contenido en el panel izquierdo.
3. Comprobar que el editor no muestra errores y revisar las operaciones en el panel derecho.

La captura [`evidencia-swagger-editor.png`](docs/api/evidencia-swagger-editor.png) muestra esta validación con la fecha y hora del sistema.

## Cómo usar la colección de Postman

1. En Postman, importar `docs/api/postman_collection.json` y `docs/api/postman_environment.json`.
2. Seleccionar el entorno **SGAC - Local (gateway)**.
3. Revisar la variable `baseUrl`, que apunta al gateway local (`http://localhost:8080`).
4. Colocar en la variable `token` un token de acceso emitido por Keycloak. El repositorio no incluye ningún token; la variable está vacía a propósito.

La colección está organizada en las mismas carpetas que las etiquetas del contrato (Convocatorias, Postulaciones y Revisión de documentos). Cada solicitud tiene los ejemplos de respuesta definidos en `openapi.yaml`, con los mismos datos.

Para ejecutar las solicitudes hace falta tener levantados el gateway, Keycloak y el servicio de Postulaciones del PFC. Cuatro operaciones ya están implementadas en la prueba de concepto del PFC; la consulta de una convocatoria, el listado de postulaciones por convocatoria y la revisión de documentos se implementarán en la PE-U2.

## Compilar los documentos

Los PDF se generan desde la carpeta `docs/` con `pdflatex` (dos pasadas):

```
pdflatex GA-TL-04-diseno-api-rest.tex
pdflatex GA-TL-04-entrega-sga.tex
```

## Uso de inteligencia artificial

La declaración de uso de inteligencia artificial está en la sección 5 del [documento de diseño](docs/GA-TL-04-diseno-api-rest.pdf).
