# 📚 Biblioteca · API REST con Spring Boot

API REST para gestionar los **libros y autores** de una biblioteca. Proyecto de práctica para trabajar
la arquitectura por capas típica de un backend Java con Spring Boot y JPA.

## Stack

- Java 17
- Spring Boot 3.1 (Spring Web, Spring Data JPA)
- Hibernate + MySQL
- Lombok
- Maven

## Arquitectura

```
controller/   → Endpoints REST (AutorController, LibroController)
service/      → Lógica de negocio y conversión entidad ↔ DTO (fábricas)
repository/   → Acceso a datos con Spring Data JPA
model/        → Entidades JPA: Autor y Libro (relación ManyToOne)
dto/          → Objetos de transferencia que expone la API
```

La API nunca devuelve las entidades directamente: trabaja con **DTOs**, y la conversión se hace en
servicios «fábrica» dedicados (`FabricaAutorService`, `FabricaLibrosService`).

## Endpoints

### Autores · `/api/v1/biblioteca`

| Método | Ruta | Qué hace |
|--------|------|----------|
| `GET` | `/api/v1/biblioteca` | Lista todos los autores |
| `GET` | `/api/v1/biblioteca/{id}` | Devuelve un autor (404 si no existe) |
| `POST` | `/api/v1/biblioteca` | Crea un autor (201) |
| `DELETE` | `/api/v1/biblioteca/{id}` | Borra un autor |

### Libros · `/api/v1/biblioteca/libros`

| Método | Ruta | Qué hace |
|--------|------|----------|
| `GET` | `/api/v1/biblioteca/libros` | Lista todos los libros |
| `GET` | `/api/v1/biblioteca/libros/{id}` | Devuelve un libro (404 si no existe) |
| `POST` | `/api/v1/biblioteca/libros` | Crea un libro (201) |
| `DELETE` | `/api/v1/biblioteca/libros/{id}` | Borra un libro |

Ejemplo de libro:

```json
{
  "isbn": "978-84-376-0494-7",
  "nombre": "Cien años de soledad",
  "editorial": "Cátedra",
  "genero": "Novela",
  "numeroPaginas": 471,
  "precio": 12.95,
  "fechaEdicion": "2007-03-01",
  "autor": { "id": 1 }
}
```

## Cómo arrancarlo

1. Crea una base de datos MySQL llamada `apirest`.
2. Pon tu usuario y contraseña de MySQL en `src/main/resources/application.properties`.
3. Arranca la aplicación:

   ```bash
   ./mvnw spring-boot:run
   ```

Hibernate crea las tablas `autores` y `libros` automáticamente (`ddl-auto=update`). La API queda en
`http://localhost:8080`.

## Autor

Fernando Teodoro Guillén · [LinkedIn](https://www.linkedin.com/in/fernando-teodoro-guillen)
