### Guía de Lectura de la Simbología:

- **`||--o|` (One-to-One Opcional):** Una Persona _puede_ tener una Solicitud. No todos en la tabla Personas son necesariamente Socios.
    
- **`||--o{` (One-to-Many Opcional):** Un Socio _puede_ tener cero o muchas Embarcaciones. El caso menciona que no es obligatorio tener nave para ser socio.
    
- **`||--|{` (One-to-Many Obligatorio):** Un Comprobante _debe_ tener al menos un Detalle (el concepto del cobro).
    
- **`|o--o|` (Zero-to-One):** Relación de la Rada con la Embarcación; una Rada puede estar vacía o tener una sola nave asignada.
    

### ¿Por qué es vital definir esto bien?

En **PostgreSQL**, esto se traduce directamente en tus `CONSTRAINTS`:

1. **One-to-One:** Se logra con una `FOREIGN KEY` que además tenga un índice `UNIQUE`.
    
2. **Many-to-One:** Es la `FOREIGN KEY` estándar.
    
3. **Many-to-Many:** No aparece directamente aquí porque usamos tablas intermedias (como `DETALLE_TRIPULACION`) para romper la relación entre Salidas y Tripulantes, lo cual es la mejor práctica en bases de datos relacionales.