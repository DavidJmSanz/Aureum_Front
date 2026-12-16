# Aureum · Frontend

Interfaz web para la gestión de una barbería y la solicitud de citas. Proyecto académico colaborativo, publicado como parte del portafolio de DavidJmSanz.

## Tecnologías

Angular 21, TypeScript, PrimeNG, RxJS y SCSS. La aplicación se encuentra en la carpeta `aureum/`.

## Funcionalidades

- Registro de barberos.
- Registro de servicios de barbería.
- Selección de servicio, fecha, barbero y horario para solicitar una cita.
- Consulta de disponibilidad mediante una API REST.

## Ejecutar

Requisitos: Node.js 22.x y npm.

```bash
cd aureum
npm ci
npm start
```

Abre `http://localhost:4200`.

## Configurar la API

El origen del backend está definido en `aureum/src/app/config/api.config.ts`. Para trabajar con el backend local, cambia `API_BASE_URL` a `http://localhost:8899`. Revisa también el destino de `aureum/proxy.conf.json` si utilizas el proxy de desarrollo.

Los servicios agregan las rutas de los recursos a ese origen; las rutas de citas utilizan `/api/api` conforme al estado actual del backend. El repositorio conserva los valores de despliegue existentes y no garantiza que el servicio remoto continúe disponible.

## Compilar y probar

Desde `aureum/`:

```bash
npm run build
npm test -- --watch=false
```

## Repositorio relacionado

[Backend Java / Quarkus](https://github.com/DavidJmSanz/Aureum_Back).

## Historial y alcance

El proyecto procede del trabajo colaborativo en [TheCrixS/Aureum_Front](https://github.com/TheCrixS/Aureum_Front). Se conservan autores y ramas. `main` presenta la versión de `develop` con documentación para el portafolio; `archivo/main-original` conserva el contenido de la antigua rama principal.

Se excluyen dependencias, compilaciones y configuración local del editor. Los identificadores de algunos commits cambian al sanear el historial. Esta publicación conserva el estado del proyecto; no certifica una revisión funcional completa ni su preparación para producción.
