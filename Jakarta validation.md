## 🧠 ¿`@AssertTrue` es de JPA?

❌ **No es de JPA**  
✔ Es de **Bean Validation** (Jakarta Validation)

```
import jakarta.validation.constraints.AssertTrue;
```

---

## 🔥 Entonces… ¿qué hace realmente?

```
@AssertTruepublic boolean isFechasValidas()
```

👉 Significa:

> “Este método debe devolver `true` para que el objeto sea válido”

Si devuelve `false` → ❌ validación falla

---

## 🎯 ¿Cuándo se ejecuta?

⚠️ Esto es clave:

👉 **NO se ejecuta automáticamente al guardar con JPA**

Solo se ejecuta cuando activas validación, por ejemplo:

```
@PostMappingpublic ResponseEntity<?> crear(@Valid @RequestBody SolicitudSalida salida) {    ...}
```

✔ El `@Valid` dispara la validación