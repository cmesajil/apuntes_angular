Ejecutar Spring Boot

## ▶️ Comandos para ejecutar

```bash
mvn exec:java -Dexec.mainClass="databasenautiges.DbSpringBootApplication"

mvn exec:java -Dexec.mainClass="databasenautiges.DbSpringBootApplication"

mvn spring-boot:run
```
---
## Archivo `application.properties`

### ¿Cómo funciona bajo el capó?

Cuando ejecutas tu aplicación (`mvn spring-boot:run`), Spring Boot lee este archivo automáticamente antes de levantar el proyecto y aplica todas las configuraciones que hayas definido.



## 🔧 Configuraciones comunes

### 🌐 Configuración del servidor

Aquí defines cosas como:

- Puerto (`server.port`)
- Context path



### 🗄️ Conexión a la Base de Datos (Muy importante)

Se especifican parámetros como:

- URL de conexión
- Usuario
- Contraseña
- Driver

Ejemplo:
```bash
spring.datasource.url=jdbc:postgresql://localhost:5432/mi_db
spring.datasource.username=usuario
spring.datasource.password=clave
```

### 🧩 Crear tus propias variables personalizadas

Puedes definir variables propias para usarlas en tu aplicación:

```bash
mi.variable.personalizada=valor
```
Y luego accederlas desde tu código con `@Value` o `@ConfigurationProperties`.


---

usar camel case para crear variables 
y ussar snake para la base de datos


JPA convierte tus objetos Java ↔ tablas en PostgreSQL

👉 Es una capa que te permite trabajar con la base de datos **usando objetos Java en vez de SQL directo**.

### Sin JPA:

```
SELECT * FROM persona;
```

### Con JPA:

```
repo.findAll();
```

💡 Traducción:

> JPA convierte tus objetos Java ↔ tablas en PostgreSQL

2. ¿Qué es el Driver de PostgreSQL?
Es básicamente:

> 🔌 El cable que permite a Java conectarse a PostgreSQL

Sin eso:  
❌ tu backend NO puede hablar con la BD

## 🔹 4. `ddl-auto=update`

```
spring.jpa.hibernate.ddl-auto=update
```

👉 Esto es MUY importante

Significa:

> “si mi clase Java cambia, actualiza la tabla automáticamente”

Ejemplo:

- agregas campo en Java → se crea en la tabla

---

⚠️ En producción se usa:

```
none
```

## 🔹 5. Mostrar SQL

```
spring.jpa.show-sql=true
```

👉 Hace que veas en consola:

```
SELECT * FROM persona;
```

💡 útil para aprender

---

## 🔹 6. Dialecto

```
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

👉 Le dice a Hibernate:

> “estoy usando PostgreSQL, genera SQL compatible”

---

