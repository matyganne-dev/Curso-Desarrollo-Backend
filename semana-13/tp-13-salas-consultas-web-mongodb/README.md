# TP 13 - Búsqueda, filtros, orden y paginación en reservas de salas (MongoDB)

### De qué trata
Este es el TP 13, continuación del TP 12. En esta etapa agregué la búsqueda de reservas, el filtro por sala, el ordenamiento y la paginación tanto en la vista web como en la consulta de la API, cuidando que al cambiar criterios o cantidad por página se vuelva a la primera página y que las páginas sigan guardando lo que elegiste.

Se mantiene la arquitectura de inyección de dependencias y la ejecución nativa con Node 20 (`--env-file=.env`).

### Cómo levantarlo
1. Ejecutá `npm install` para bajar las dependencias.
2. Copiá el archivo `.env.example`, renombralo a `.env` y pegá tu propia cadena de conexión de Atlas (asegurando que apunte a la BD `reservas_salas_u13` o la base configurada para el TP).
3. Asegurate de tener los registros de prueba cargados en la colección de MongoDB.
4. Levantá el servidor con `node --env-file=.env src/index.js` (o `npm start`).

### Cómo funciona lo nuevo (Búsqueda vs. Filtro, Orden y Paginación)
- **Búsqueda (`q`) frente a filtro (`sala`):**
  - `q` busca coincidencias parciales dentro del nombre del estudiante sin distinguir mayúsculas o minúsculas, tratando los signos de puntuación o símbolos como texto común (por ejemplo `A+B`, `[` o `.`).
  - `sala` filtra por el nombre exacto de la sala cuando se indica un valor.
- **Orden y paginación:**
  - Permite ordenar por estudiante o por cantidad de personas (`personas-asc` y `personas-desc`), desempatando por identificador cuando hay empates.
  - Pagina los resultados con `pagina` (por defecto `1`, de `1` a `1000`) y `limite` (por defecto `2`, de `1` a `20`), devolviendo `datos`, `pagina`, `limite`, `total` y `paginas`.
  - En el formulario web no hay campo de página: al buscar o cambiar `limite` vuelve a la página `1`, y los enlaces de `Anterior`, `Siguiente` o `Volver a la primera página` mantienen los criterios elegidos.
- **Criterios permitidos y validaciones:**
  - En `GET /reservas` y `GET /api/reservas/consulta` solo se aceptan `q`, `sala`, `orden`, `pagina` y `limite` como un único texto por parámetro. Cualquier parámetro desconocido, repetido, vacío o fuera de rango responde con estado `400` tanto en la API como en la web.

### Rutas y Endpoints

**Rutas Web**
- **GET** `/reservas` y **GET** `/reservas/:id`: Listado y detalle de reservas (`200`, `400` ID inválido, `404` inexistente).
- **GET / POST** `/reservas/nueva` y `/reservas/:id/editar`: Alta y edición completa (`303` en éxito, `400` en error).
- **GET / POST** `/reservas/:id/estado`: Formulario y actualización parcial solo de `estado` (`303` a `/reservas/:id` | `400` | `404`).
- **GET / POST** `/reservas/:id/eliminar`: Confirmación de lectura (`200`) y borrado físico si recibe únicamente `confirmar=si` (`303` a `/reservas` | `400` | `404`).

**Endpoints API**
- **GET** `/api/reservas/consulta`: Consulta con `q`, `sala`, `orden`, `pagina` y `limite` en formato JSON (`200` | `400`).
- **GET** `/api/reservas`: Devuelve los datos paginados, filtrados y proyectados en formato JSON (`200`).
- **GET** `/api/reservas/:id`: Devuelve el detalle de una reserva específica (`200` | `400` | `404`).
- **POST** `/api/reservas`: Crea una reserva validada (`201` | `400`).
- **PUT** `/api/reservas/:id`: Reemplazo total del recurso (`200` | `400` | `404`).
- **PATCH** `/api/reservas/:id`: Modificación parcial de `estado` (`200` | `400` | `404`).
- **DELETE** `/api/reservas/:id`: Eliminación física del documento (`204` sin cuerpo | `400` | `404`).

### Casos de Prueba y Evidencia de Ejecución

| Caso | Resultado observado | Evidencia / Verificación |
| :--- | :--- | :--- |
| **Consulta sin parámetros (API y Web)** | `GET /api/reservas/consulta` devolvió `200` (`total=6, pagina=1, limite=2, paginas=3, datos=2`); `GET /reservas` devolvió `200` con 2 tarjetas. | Se verificaron los 6 registros iniciales de la base `reservas_salas_u13` (`Matias prueba`, `Nico c`, `Nixol prueba`, `carla (A+B)`, `pau`, `rebeca`). |
| **Búsqueda, filtro, orden y paginación** | `200` en `/api/reservas/consulta` y `/reservas` con `q`, `sala`, `orden=personas-asc`, `pagina` y `limite`. | En la base `reservas_salas_u13` los registros no coinciden con `"ana"` (`total=0` en esas pruebas); al cambiar criterios o página se mantuvo la estructura de respuesta. |
| **Signos literales (`A+B`, `[`, `.`)** | `q=A+B` devolvió `200` con `carla (A+B)` (`total=1, paginas=1, datos=1`); `q=[` y `q=.` devolvieron `200` con `total=0, paginas=0, datos=[]`. | El signo `+` se buscó literalmente sin error ni coincidencias extra, y `[` y `.` no rompieron la consulta. |
| **Sin coincidencias y página fuera de rango** | `q=ZZZ` y `pagina=3` fuera de rango devolvieron `200` con `datos=[]` en API y el mensaje correspondiente en `/reservas`. | La respuesta se mantuvo estable sin errores internos. |
| **Errores 400 (API y Web)** | `pagina=0`, `pagina=1.5`, `limite=21`, `orden=inventado`, `q` repetido, `sort=1` y `GET /reservas?pagina=0` devolvieron `400`. | Tras actualizar el manejo de `ENTRADA_INVALIDA` en `src/middleware/errores.js` y reiniciar el servidor, la API respondió `400` en JSON y la web respondió `400` en HTML con título `"Solicitud invalida"`. |
| **Continuidad del CRUD y limpieza** | Alta (`201`), consulta (`200`), reemplazo (`200`), cambio de estado (`200`), borrado (`204`), consulta tras borrar (`404`) y `GET /api/reservas/consulta` (`total=6`). | El registro temporal de prueba se eliminó por completo y quedaron exactamente los 6 registros iniciales intactos. |

### Seguridad
Los archivos sensibles como `.env` y el directorio `node_modules` están en el `.gitignore` para no filtrar la conexión del clúster de Atlas.