src/app/
│
├── auth/
│   ├── login/
│   ├── recover-password/
│   └── auth.service.ts
│
├── solicitud/
│   ├── crear-solicitud/
│   ├── lista-solicitudes/
│   ├── detalle-solicitud/
│   └── solicitud.service.ts
│
├── evaluacion/
│   ├── verificar-datos/
│   ├── aprobar-rechazar/
│   └── evaluacion.service.ts
│
├── shared/
│   └── models/



¡Entendido! Vamos a desglosar exactamente qué debe tener tu proyecto para cumplir con la **US-A1** en Angular 21. Esta es tu "hoja de ruta" paso a paso.

---

## 1. La Estructura de Archivos

Asegúrate de tener estos archivos en su lugar. No todos son componentes; recuerda la diferencia:

- **`src/app/features/auth/auth.model.ts`** (Archivo manual): Define cómo lucen los datos.
    
- **`src/app/features/auth/auth.service.ts`** (`ng g s ...`): El cerebro que maneja el token.
    
- **`src/app/features/auth/login/`** (`ng g c ...`): La parte visual (HTML/TS/CSS).
    
- **`src/app/core/interceptors/auth.interceptor.ts`** (Archivo manual): Pega el token en tus llamadas al backend.
    
- **`src/app/core/guards/auth.guard.ts`** (Archivo manual): Bloquea el acceso a quienes no están logueados.
    

---

## 2. Checklist de Código (Paso a Paso)

### Paso A: Configuración Global (`app.config.ts`)

Para que tu app pueda hablar con el backend y usar interceptores, debes tener esto:

- [ ] Importar `provideHttpClient`.
    
- [ ] Configurar `withInterceptors([authInterceptor])`.
    

### Paso B: El Modelo (`auth.model.ts`)

Tu lista de "ingredientes" debe tener al menos:

- [ ] `interface LoginCredentials`: Con `email` y `password`.
    
- [ ] `interface AuthResponse`: Con `token` y los datos del usuario que envía el backend.
    

### Paso C: El Servicio (`auth.service.ts`)

Este es el archivo con el decorador `@Injectable`. Debe tener:

- [ ] **Un Signal privado**: `private currentUser = signal<AuthResponse | null>(null)`.
    
- [ ] **Un Signal público (computado)**: `isAuthenticated = computed(() => !!this.currentUser())`.
    
- [ ] **Método `login()`**: Usa `http.post` para enviar las credenciales.
    
- [ ] **Persistencia**: Guardar el token en `localStorage` dentro del `tap` del login.
    

### Paso D: El Componente de Login (`login.component.ts`)

Aquí es donde el usuario interactúa:

- [ ] **Formulario Reactivo**: Usa `FormGroup` para capturar email y contraseña.
    
- [ ] **Validaciones**: Que el botón de "Entrar" no funcione si el email está mal escrito.
    
- [ ] **Inyección**: Usa `inject(AuthService)` para llamar al método de login.
    
- [ ] **Redirección**: Si el login es exitoso, usar `Router` para enviarlo a la página principal.
    

### Paso E: La Seguridad (`auth.guard.ts`)

No sirve de nada loguearse si cualquiera puede escribir la URL y entrar.

- [ ] **Función Guard**: Que verifique si `authService.isAuthenticated()` es true.
    
- [ ] **Protección de rutas**: En tu archivo de rutas (`app.routes.ts`), añade `canActivate: [authGuard]` a las rutas privadas.
    

---

## 3. ¿Cómo probar que funciona? (Criterios de Aceptación)

1. **Intento fallido**: Si pongo un correo mal, el botón debe estar deshabilitado.
    
2. **Intento correcto**: Al dar clic en entrar, el navegador debe guardar el token en la pestaña de "Application" (Storage) de las herramientas de desarrollador.
    
3. **Navegación**: El sistema me debe llevar automáticamente a la lista de solicitudes.
    
4. **Bloqueo**: Si intento entrar a `/solicitudes` sin loguearme, el sistema me debe expulsar de vuelta al login.
    

---

### Un pequeño consejo de "compañero":

Como estás en **Angular 21**, aprovecha que los componentes son **Standalone** por defecto. No te preocupes por archivos `module.ts`. Si necesitas usar el formulario en tu `LoginComponent`, solo añádelo en la lista de `imports: [ReactiveFormsModule]` dentro del mismo archivo `.ts`.

¿Por cuál de estos pasos quieres que empecemos a escribir el código real?