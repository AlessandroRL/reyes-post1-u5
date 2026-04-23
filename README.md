# Unidad 5: Persistencia con Spring Data JPA
**Estudiante:** Alessandro Reyes 
**Repositorio:** reyes-post1-u5

## 1. Arquitectura del Proyecto
Se implementó una arquitectura en 4 capas siguiendo las mejores prácticas de Spring Boot:
* **Entity:** Mapeo objeto-relacional con JPA.
* **Repository:** Abstracción de datos usando el patrón Repository.
* **Service:** Lógica de negocio y puente entre datos y presentación.
* **Controller:** API REST para interacción externa.

## 2. Endpoints Disponibles
* `GET /api/productos`: Lista todos los productos.
* `POST /api/productos`: Crea un nuevo producto (enviar JSON).
* `GET /api/productos/{id}`: Busca un producto por su ID.
* `DELETE /api/productos/{id}`: Elimina un registro.

## 3. Base de Datos
Se utiliza **H2 Database** en memoria. Se puede acceder a la consola de gestión en:
`http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:tiendadb`)

## 4. Evidencias de Funcionamiento
![Prueba de Endpoints](assets/evidencia_u5.png)
