## ✅ `@Data`

`@Data` en Project Lombok genera:

- ✔️ getters
- ✔️ setters
- ✔️ `toString()`
- ✔️ `equals()` / `hashCode()`
- ✔️ **constructor vacío (`@NoArgsConstructor`)** ⚠️ _solo si aplica_

Hace TODO:

```
@Data
```

---

## ✅ `@Getter` / `@Setter`

Solo lo básico:

```
@Getter@Setter
```

---

## ✅ `@NoArgsConstructor`

Constructor vacío:

```
@NoArgsConstructor
```

---

## ✅ `@AllArgsConstructor`

Constructor con todos los campos:

```
@AllArgsConstructor
```
---

## ❌ Sin `@Builder`

```c
Persona p = new Persona(    null,    "cristian",    "mesajil",    "7543677",    "correo",    "telefono",    LocalDateTime.now());
```

👉 feo  
👉 fácil equivocarte en el orden

---

## ✅ Con `@Builder`

```java
Persona p = Persona.builder()    .nombres("cristian")    .apellidos("mesajil")    .dni("7543677")    .correo("correo")    .telefono("telefono")    .fechaRegistro(LocalDateTime.now())    .build();
```

👉 mucho más claro  
👉 no importa el orden  
👉 más mantenible