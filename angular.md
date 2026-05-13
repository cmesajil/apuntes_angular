	Al usar el decorador `@Injectable`, Angular garantiza que el servicio sea un **Singleton**. Esto significa que existe **una sola instancia** en toda tu aplicación. Si el `LoginComponent` guarda el token ahí, el `SolicitudComponent` verá ese mismo token exactamente.


### 1. Generar el Servicio de Autenticación

Este comando crea el "cerebro" que manejará el token y la comunicación con el servidor.

Bash

```
ng generate service features/auth/auth
```

- **Qué hace:** Crea `auth.service.ts` y su archivo de pruebas `.spec.ts` dentro de la carpeta de funcionalidad.
    

### 2. Generar el Componente de Login

Este comando crea la interfaz visual donde el usuario ingresará sus credenciales.

Bash

```
ng generate component features/auth/login
```

El archivo `app.config.ts` es el **centro de mando** de las aplicaciones modernas de Angular (versiones 17 en adelante). En tu proyecto de **Angular 21**, este archivo reemplaza lo que antiguamente se hacía en el `app.module.ts`.

Su función principal es configurar los **Providers** globales; es decir, registrar todas las herramientas y servicios que toda tu aplicación necesita para funcionar antes de que se muestre el primer componente.

---

### ¿Para qué sirve exactamente?

Imagina que tu aplicación es un edificio. El `app.config.ts` es donde instalas los servicios básicos (agua, luz, internet) para que todas las habitaciones (componentes) puedan usarlos.

Aquí es donde configuras:

- **El Enrutamiento:** Qué URL corresponde a cada componente.
    
- **El Cliente HTTP:** Para que tu aplicación pueda hablar con servidores externos.
    
- **Los Interceptores:** Como el `authInterceptor` que creamos, para que se aplique a cada petición.
    
- **Animaciones y Localización:** Configurar el idioma o efectos visuales globales.