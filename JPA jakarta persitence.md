### 3. El Mapeo a la Base de Datos (`@Entity` y `@Table`)

Aquí es donde respondo a tu duda principal. Estas dos anotaciones le dicen a Java cómo se relaciona tu clase con la base de datos:

- **`@Entity`** Le dice al framework (como Hibernate) que **esta clase es una Entidad**. Esto significa que cada objeto que crees de esta clase representará una fila en la base de datos.
    
- **`@Table(name = "persona")`** Aquí especificas el **nombre exacto de la tabla** en la base de datos. Si no pones esta anotación, JPA asumirá que la tabla se llama igual que la clase. Se usa mucho cuando tu clase en Java se llama `Persona` (en singular), pero en tu base de datos la tabla se llama `personas` o `tbl_persona`.

# 🧠 ¿Para qué sirve `PersonaRepository`?

```
public interface PersonaRepository extends JpaRepository<Persona, Long> {}
```

👉 Esto le dice a Spring Data JPA:

> “Oye, crea automáticamente todo el CRUD para la entidad `Persona`”

---

# 🔥 ¿Qué obtienes GRATIS?

Sin escribir nada, ya tienes métodos como:

```
repo.findAll();     // SELECT * FROM personarepo.findById(1L);  // SELECT * WHERE id = 1repo.save(persona); // INSERT o UPDATErepo.deleteById(1L);// DELETE
```

💡 Puedes crear metodos adicionales aparte de CRUD.

### 1. La Capa Controller: Usa `@RestController`

En tu carpeta de controladores, donde defines los `@GetMapping`, `@PostMapping`, `@PutMapping`, etc., debes usar **`@RestController`** en lugar de `@Controller` a secas.

- **¿Por qué `@RestController`?** Porque es una combinación de `@Controller` y `@ResponseBody`. Esto le dice a Spring Boot que el resultado de tus métodos (como una lista de personas) se debe convertir automáticamente a formato JSON para enviárselo al frontend.
    

Java

```
@RestController
@RequestMapping("/personas")
public class PersonaController {
    // Tus endpoints aquí
}
```

---

### 2. La Capa Service: Usa `@Service`

En tu carpeta de servicios, donde aplicas la lógica de negocio y llamas a los métodos de tu repositorio (`PersonaRepository`), **debes usar la anotación `@Service`**.

- **¿Por qué es obligatoria?** Porque le dice a Spring: _"Oye, esta clase es un componente de negocio. Crea una instancia de ella (un Bean) y tenla lista en memoria"_.
    
- Si no le pones `@Service`, Spring Boot no sabrá que la clase existe. Por lo tanto, cuando intentes inyectar el servicio dentro del controlador mediante el constructor, la aplicación **fallará al arrancar** porque no encontrará el Bean.
    

---

### ¿Cómo se conectan las 3 capas correctamente?

Para seguir las mejores prácticas, la base de datos (JPA) no se debe usar directamente en el controlador. El flujo de información correcto es el siguiente:

1. **`PersonaRepository` (Capa de Datos):** Solo se encarga de las consultas SQL/JPA.
    
2. **`PersonaService` (Capa de Negocio):** Usa el repositorio, aplica validaciones o cálculos.
    
3. **`PersonaController` (Capa Web):** Usa el servicio para responder a las peticiones HTTP.
# @Repository

Al heredar de `JpaRepository` (que a su vez hereda de `CrudRepository` y `PagingAndSortingRepository`), Spring Data JPA hace dos cosas por ti automáticamente tras bambalinas:

1. **Escaneo y detección:** Durante el arranque de la aplicación, Spring busca interfaces que extiendan de `Repository` o sus subtipos. Al encontrar tu `PersonaRepository`, sabe exactamente de qué se trata.
    
2. **Implementación automática:** Spring crea automáticamente una clase que implementa tu interfaz (usando la implementación por defecto de Spring llamada `SimpleJpaRepository`).
    
3. **Registro como Bean:** Esa implementación automática ya viene marcada internamente con `@Repository`.
    

Por lo tanto, **Spring ya sabe que es un componente de persistencia**, te permite inyectarlo con `@Autowired` (o mediante el constructor) en tu controlador y te da acceso a todos los métodos CRUD (`save()`, `findAll()`, `findById()`, etc.) sin que tú tengas que escribir ni una sola línea de código SQL.

# @Autowire 
Aunque esta forma funciona y es más corta visualmente, la **inyección por constructor** (como lo tienes tú) se considera la mejor práctica por tres razones muy importantes:

#### 1. Permite usar variables `final`

Al declarar `private final PersonaRepository repo;`, te aseguras de que una vez que Spring le pasa el repositorio al controlador, esa variable no pueda ser cambiada ni quedar como `null` por accidente en ninguna otra parte del código. Da **inmutabilidad** y seguridad.

#### 2. Facilita las pruebas unitarias (Testing)

Si en el futuro quieres hacer una prueba para este controlador, puedes crear la clase `PersonaController` manualmente en tu test y pasarle un repositorio falso (_mock_) directamente en el constructor: `new PersonaController(miRepoFalso)`. Si usaras `@Autowired` en la variable, tendrías que levantar todo el contexto de Spring solo para pasarle el repositorio, lo cual hace los tests más lentos y complejos.

#### 3. Detectas errores al compilar, no al ejecutar

Si por algún motivo Spring no encuentra el `PersonaRepository`, tu aplicación ni siquiera va a compilar o fallará inmediatamente al arrancar, lo cual te avisa del error al instante en lugar de lanzar un molesto `NullPointerException` en mitad de la ejecución.

---

### ¿Cuándo sí se necesita poner `@Autowired`?

Solo hay un caso específico donde estarías obligado a usarlo: si tu clase tuviera **dos o más constructores** diferentes. En ese escenario, Spring no sabría cuál de todos debe usar para inyectar los datos, por lo que tendrías que poner `@Autowired` encima del constructor exacto que quieres que Spring utilice.

Pero como en el 99% de los casos solo necesitas un constructor, **puedes omitir la anotación por completo**. Tu código queda más limpio, moderno y profesional.


## 🔥 ¿Qué es realmente `@PrePersist`?

Es un método que **se ejecuta SOLO cuando vas a guardar el objeto por primera vez (INSERT)**.

Ejemplo real:

```
personaRepository.save(socio);
```

👉 Internamente pasa esto:

1. Creas el objeto `Socio`
2. Llamas a `save()`
3. **JPA detecta que es nuevo**
4. 💥 Ejecuta `@PrePersist`
5. Luego hace el `INSERT` en la BD

---

## 🧠 Entonces tu método hace esto:

```
@PrePersistpublic void prePersist() {    if (this.estadoSocio == null) {        this.estadoSocio = EstadoSocio.ACTIVO;    }    if (this.fechaIngreso == null) {        this.fechaIngreso = LocalDate.now();    }}
```

👉 Traducción humana:

> “Antes de guardar, si no me dieron valores, yo mismo me completo con valores por defecto”
