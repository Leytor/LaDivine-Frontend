# La Divine — Frontend

Aplicación web de página única (SPA) para la gestión de funciones teatrales, reservas y venta de entradas. Desarrollada en equipo en la asignatura Ingeniería de Software de la Universidad Católica del Norte durante el primer semestre de 2026, en un contexto de simulación profesional con un cliente.

La aplicación dispone de vistas para clientes y administradores y consume la API REST de La Divine, desarrollada en ASP.NET Core.

## Funcionalidades

| Área | Funcionalidad |
| --- | --- |
| Autenticación | Registro, inicio de sesión, cambio de contraseña y rutas protegidas |
| Administración | Gestión de usuarios, habilitación y deshabilitación de cuentas |
| Cartelera | Registro y consulta de funciones vigentes; filtros por nombre y fecha |
| Reservas | Selección de asientos, consulta y cancelación de reservas |
| Pagos | Vistas de pago y confirmación |
| Reportes | Interfaz de consulta de reportes de ventas |

## Tecnologías

- React 19 y TypeScript 6.
- Vite 8 para desarrollo y compilación.
- CSS y Tailwind CSS 4 (dependencia declarada).
- React Router para navegación y protección de rutas.
- Axios para comunicación HTTP y js-cookie para gestión de cookies.
- ESLint para análisis estático de código.

## Arquitectura y organización

```text
.
├── public/                 # Recursos estáticos y capturas
├── src/
│   ├── assets/             # Imágenes y recursos gráficos
│   ├── components/         # Vistas y componentes React
│   ├── config/             # URL base de la API
│   ├── interfaces/         # Tipos e interfaces TypeScript
│   ├── services/           # Servicios HTTP
│   ├── styles/             # Estilos de las vistas
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── package-lock.json
```

El servicio HTTP centralizado (`src/services/api.ts`) utiliza Axios, incorpora el token almacenado en una cookie mediante el encabezado Authorization Bearer y, ante una respuesta HTTP 401, elimina dicha cookie y redirige al usuario.

## Contribuciones personales

Mi rol durante el proyecto académico fue líder de equipo y desarrollador de software. En este repositorio, mi contribución técnica identificada en el historial corresponde a la implementación de la interfaz del reporte de ventas y la participación en la integración del código. Mis principales aportes adicionales se encuentran en el repositorio del backend.

Las funcionalidades generales de la plataforma corresponden al trabajo del equipo.

## Instalación y ejecución local

Se requiere Node.js compatible con la versión de Vite declarada, npm y un backend configurado en un entorno de desarrollo propio.

Desde la raíz del repositorio:

```bash
npm ci
npm run dev
```

Vite indica en la consola la dirección del servidor de desarrollo, normalmente `http://localhost:5173`.

### Conexión con el backend

La versión actual utiliza `src/config/config.ts`, que define la URL base `http://localhost:5000/api`. Ajustar ese archivo si la API local utiliza otro puerto. La variable `VITE_API_URL` descrita en la documentación de las primeras iteraciones no es leída por la configuración actual mostrada.

No conectar esta copia a la infraestructura original del proyecto sin autorización.

### Otros comandos

| Comando | Propósito |
| --- | --- |
| `npm run build` | Compilación TypeScript y Vite |
| `npm run lint` | Análisis estático con ESLint |
| `npm run preview` | Vista previa de la compilación |

## Rutas documentadas

| Ruta | Acceso | Componente |
| --- | --- | --- |
| `/` | Público | Login |
| `/login` | Público | Login |
| `/register` | Público | Register |
| `/dashboard/*` | Protegido | Dashboard |

Las rutas públicas y protegidas utilizan `PublicRoute` y `ProtectedRoute` para gestionar las redirecciones según el estado de autenticación. Este cuadro procede de la documentación de las primeras iteraciones y no pretende enumerar todas las subrutas finales.

## Vista previa

Capturas históricas incluidas en el repositorio. No representan una ejecución nueva de esta copia.

### Inicio de sesión

![Inicio de sesión](public/Login.png)

### Panel principal

![Panel principal](public/InicioDashboard.png)

### Registro de funciones

![Registro de funciones](public/RegistrarFuncion.png)

### Consulta de reservas

![Consulta de reservas](public/ConsultarReserva.png)

## Identidad visual y estándares

La documentación original establece la siguiente paleta de colores:

| Uso | Color |
| --- | --- |
| Primario | `#8B0000` |
| Secundario | `#C0A060` |
| Crítico | `#D64045` |
| Advertencia | `#E6C229` |
| Acento | `#F5F0E8` |

Componentes e interfaces en PascalCase; funciones, variables y estados en camelCase. Código preferentemente en inglés y documentación en español.

## Casos de prueba documentados

| Caso | Resultado esperado documentado |
| --- | --- |
| Correo con formato inválido | Mensaje de error en el inicio de sesión |
| Búsqueda de usuario inexistente | Mensaje de error |
| Deshabilitación de usuario | Modal de confirmación |
| Acceso sin sesión a `/dashboard` | Redirección al inicio de sesión |
| Acceso a `/login` con sesión activa | Redirección al dashboard |
| Fecha de función inválida (FUN-001) | Mensaje de error |
| Cartelera sin funciones (FUN-002) | Mensaje de ausencia de funciones |
| Filtro sin coincidencias (FUN-002) | Mensaje de ausencia de resultados |
| Asiento ocupado (FUN-003) | Selección no disponible |
| Consulta sin reservas (FUN-004) | Mensaje de ausencia de reservas |

Son casos de prueba de la documentación original, no resultados de una nueva ejecución.

## Sobre esta copia

Proyecto académico colaborativo adaptado para portafolio, conservando la atribución colectiva en el historial Git. Se retiró del historial una captura que contenía datos personales. Se comprobó la correspondencia del contenido versionado de las 73 versiones originales, excepto la imagen retirada. Los identificadores de los commits afectados pueden diferir de los originales. La compilación, las pruebas y la ejecución de esta copia no han sido verificadas nuevamente.
