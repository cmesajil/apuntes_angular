salir de postgres \q
inicia el servidor

sudo systemctl start postgresql

verifica el estado

sudo systemctl status postgresql

entra a postgres

sudo -u postgres psql

crea tu base de datos

CREATE DATABASE club_nautico;

entra a tu base de datos

\c club_nautico

crear tablas

CREATE TABLE persona (
    id SERIAL PRIMARY KEY,
    nombres VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    dni VARCHAR(15) UNIQUE NOT NULL,
    correo VARCHAR(100) UNIQUE NOT NULL,
    telefono VARCHAR(20),
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE solicitud_socio (
    id SERIAL PRIMARY KEY,
    persona_id INT NOT NULL,
    fecha_solicitud TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    estado VARCHAR(20) DEFAULT 'pendiente',
    observaciones TEXT,
    
    FOREIGN KEY(persona_id) REFERENCES persona(id)
);

prueba de uso 

INSERT INTO persona (nombres, apellidos, dni, correo)
VALUES ('Ana', 'Torres', '87654321', 'ana@gmail.com');

INSERT INTO solicitud_socio (persona_id)
VALUES (1);

SELECT * FROM solicitud_socio;


mostrar usuarios 
\du
\dt  mostrar tablas

Para borrar una tabla completa de una base de datos (incluyendo su estructura, datos, índices y restricciones), se utiliza el comando **DROP TABLE**. 

### Sintaxis Básica

```SQL
DROP TABLE nombre_tabla;
```

### Mejores Prácticas y Variantes

- **Eliminación Segura**: Usa la cláusula `IF EXISTS` para evitar errores si la tabla no existe.
    
    ```
    DROP TABLE IF EXISTS nombre_tabla;
    ```
    
- **Eliminar Múltiples Tablas**: Puedes especificar varias tablas separadas por comas en una sola sentencia.
    
    ```
    DROP TABLE tabla1, tabla2, tabla3;
    ```
    
- **Eliminar Todas las Tablas (MySQL/MariaDB)**: Si necesitas vaciar una base de datos pero no tienes permisos para eliminar la base de datos en sí, puedes generar y ejecutar un script dinámico o usar herramientas como **phpMyAdmin** seleccionando todas las tablas y eligiendo la opción "Bajar" o "Drop".
    
    ```
    -- Ejemplo para generar el script de todas las tablas en MySQL
    SELECT CONCAT('DROP TABLE IF EXISTS ', table_name, '; ') 
    FROM information_schema.tables 
    WHERE table_schema = 'nombre_base_de_datos';
    ```
    

### Diferencias Clave

- **DROP TABLE**: Elimina la tabla y su estructura permanentemente. 
    
- **DELETE**: Elimina solo los registros (filas) dentro de la tabla, manteniendo la estructura. 
    
- **TRUNCATE TABLE**: Elimina todos los registros rápidamente y reinicia los contadores de autoincremento, pero mantiene la estructura de la tabla. 
    

**Advertencia**: La operación `DROP TABLE` es irreversible. Se recomienda realizar una **copia de seguridad** de los datos antes de ejecutar este comando.