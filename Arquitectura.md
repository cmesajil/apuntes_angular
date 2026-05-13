
# 🧠 ¿Qué son Service y Controller?

Piensa en esto como capas:

```
Controller → Service → Repository → BD
```

Cada una tiene un rol claro.

---

## 🎮 Controller (la “puerta de entrada”)

Es lo que recibe las peticiones HTTP:

- GET → obtener datos
- POST → crear
- PUT → actualizar
- DELETE → eliminar

Ejemplo:

```Java
@RestController
@RequestMapping("/personas")
public class PersonaController {

    private final PersonaService service;

    public PersonaController(PersonaService service) {
        this.service = service;
    }

    @GetMapping
    public List<Persona> listar() {
        return service.listar();
    }

    @PostMapping
    public Persona guardar(@RequestBody Persona persona) {
        return service.guardar(persona);
    }
}
```

👉 El controller **NO debería tener lógica compleja**  
Solo:

- recibir datos
- validarlos (ligero)
- llamar al service

---

## ⚙️ Service (la “cabeza” del sistema)

Aquí vive la lógica de negocio.

Ejemplo:

```Java
@Service
public class PersonaService {

    private final PersonaRepository repository;

    public PersonaService(PersonaRepository repository) {
        this.repository = repository;
    }

    public List<Persona> listar() {
        return repository.findAll();
    }

    public Persona guardar(Persona persona) {
        // lógica extra aquí (validaciones, reglas, etc.)
        return repository.save(persona);
    }
}
```

---

## 🔥 ¿Por qué no usar Repository directo en Controller?

Podrías… pero sería mala práctica 😅

Porque el **Service te permite**:

- centralizar lógica
- reutilizar código
- aplicar reglas de negocio
- manejar transacciones
- escalar el proyecto sin caos