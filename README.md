# Clima

Aplicación web frontend en **Angular 12** para consultar el clima actual de una ciudad mediante la API de [OpenWeatherMap](https://openweathermap.org/api).

El usuario escribe el nombre de una ciudad, solicita el clima y la interfaz muestra temperatura (°C), humedad y condición climática. Incluye estados de carga y manejo de errores cuando la ciudad no existe o la petición falla.

---

## Características

- Búsqueda de clima por nombre de ciudad
- Visualización de:
  - **Temperatura** en grados Celsius (convertida desde Kelvin)
  - **Humedad** relativa
  - **Condición climática** (`weather[0].main` de OpenWeatherMap, p. ej. `Clear`, `Clouds`, `Rain`)
- Indicador de carga mientras se espera la respuesta
- Alerta de error temporal si la consulta falla
- Interfaz con Bootstrap (tema **Bootswatch Materia**)
- Barra de navegación con el nombre de la app

---

## Stack tecnológico

| Tecnología | Versión / detalle |
|---|---|
| Angular | ~12.2 |
| TypeScript | ~4.3 |
| RxJS | ~6.6 |
| Angular CLI | ~12.2 |
| HTTP | `HttpClientModule` |
| Formularios | `FormsModule` (`ngModel`) |
| UI | Bootswatch Materia 4.5 (CDN) |
| API externa | OpenWeatherMap Current Weather Data |

---

## Estructura del proyecto

```text
src/
├── app/
│   ├── components/
│   │   ├── dashboard/     # Formulario de búsqueda y resultados
│   │   └── navbar/        # Barra superior
│   ├── services/
│   │   └── clima.service.ts   # Llamadas HTTP a OpenWeatherMap
│   ├── app.component.*
│   └── app.module.ts
├── environments/
├── index.html
├── main.ts
├── polyfills.ts
└── styles.css
```

### Componentes

| Componente | Rol |
|---|---|
| `NavbarComponent` | Muestra el brand **Clima** en la barra superior |
| `DashboardComponent` | Input de ciudad, botón de consulta, spinner, tarjeta de resultados y alerta de error |
| `AppComponent` | Contenedor raíz que ensambla navbar + dashboard |

### Servicio

`ClimaService` (`src/app/services/clima.service.ts`)

- Expone `getClima(ciudad: string): Observable<any>`
- Construye la URL de OpenWeatherMap con la API key y el parámetro `q` (ciudad)
- Endpoint usado: `http://api.openweathermap.org/data/2.5/weather`

### Flujo de la aplicación

1. El usuario escribe una ciudad en el input.
2. Al pulsar **OBTENER CLIMA**, `DashboardComponent.obtenerClima()` activa el spinner.
3. `ClimaService.getClima()` hace un `GET` a OpenWeatherMap.
4. Si la respuesta es correcta:
   - Se convierte la temperatura: `temp (K) - 273` → °C
   - Se muestran humedad y condición climática
5. Si falla (ciudad inválida, red, API, etc.):
   - Se muestra una alerta de error durante ~3 segundos
   - Se limpia el campo de ciudad

---

## Requisitos previos

- **Node.js** compatible con Angular 12 (recomendado: **Node 14.x o 16.x**)
- **npm** (incluido con Node)
- Cuenta / API key gratuita en [OpenWeatherMap](https://home.openweathermap.org/users/sign_up)

> **Nota sobre Node moderno (18+ / 24):** Angular 12 usa un toolchain Webpack antiguo. En Node reciente puede fallar el bundling por OpenSSL (`error:0308010C:digital envelope routines::unsupported`). En ese caso conviene usar una versión de Node soportada (nvm-windows / fnm), o un ajuste temporal local solo para preview.

---

## Instalación

```bash
# Clonar o abrir el proyecto
cd clima

# Instalar dependencias
npm install
```

Si aparecen conflictos de peer dependencies en entornos nuevos:

```bash
npm install --legacy-peer-deps
```

---

## Configuración de la API key

La API key se define hoy en `src/app/services/clima.service.ts`:

```ts
url = 'http://api.openweathermap.org/data/2.5/weather?&appid=';
key = 'TU_API_KEY';
```

1. Crea una cuenta en OpenWeatherMap.
2. Genera o copia tu API key.
3. Reemplaza el valor de `key` en el servicio.

**Importante:** no subas claves reales a repositorios públicos. Idealmente muévela a variables de entorno o a `environment.ts` / `environment.prod.ts` y excluye secretos del control de versiones.

Las keys nuevas de OpenWeatherMap pueden tardar unos minutos en activarse.

---

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm start` / `ng serve` | Servidor de desarrollo en `http://localhost:4200/` con recarga en caliente |
| `npm run build` / `ng build` | Build de producción; salida en `dist/clima/` |
| `npm run watch` | Build en modo watch con configuración `development` |
| `npm test` / `ng test` | Pruebas unitarias con Karma + Jasmine |

---

## Cómo ejecutar en desarrollo

```bash
npm start
```

Abre el navegador en:

```text
http://localhost:4200/
```

Cambios en el código se reflejan automáticamente mientras el servidor esté activo.

### Build de producción

```bash
npm run build
```

Los artefactos quedan en `dist/clima/`.

---

## Uso de la interfaz

1. En el campo **Ingrese Ciudad**, escribe un nombre (p. ej. `Bogota`, `Madrid`, `London`).
2. Pulsa **OBTENER CLIMA** (el botón se deshabilita si el campo está vacío).
3. Espera el spinner.
4. Revisa la tarjeta con temperatura, humedad y clima.
5. Si la ciudad no se encuentra u ocurre un error, verás la alerta **ERROR AL OBTENER EL CLIMA**.

---

## Detalles técnicos relevantes

- **Conversión de temperatura:** OpenWeatherMap entrega Kelvin por defecto; la app resta `273` para aproximar Celsius.
- **Enlace HTTP:** el servicio usa `http://` (no `https://`). En algunos entornos (navegadores o hosts que fuerzan HTTPS) puede haber bloqueo de contenido mixto; si ocurre, cambia la URL del servicio a `https://api.openweathermap.org/...`.
- **Estilos:** Bootswatch Materia se carga desde CDN en `src/index.html`.
- **Módulos Angular usados:** `BrowserModule`, `FormsModule`, `HttpClientModule`.
- No hay routing: la app es una sola vista (navbar + dashboard).

---

## Pruebas

```bash
npm test
```

Ejecuta la suite unitaria con Karma. Existen specs generados por el CLI para los componentes principales (`*.spec.ts`).

---

## Posibles mejoras

- Mover la API key a `environment` / variables de entorno
- Usar `https` en la URL de la API
- Mostrar iconos oficiales de OpenWeatherMap
- Localizar textos de condición climática al español
- Validación más clara de ciudad vacía / caracteres especiales
- Migrar a una versión reciente de Angular y Node LTS

---

## Licencia / uso

Proyecto privado de aprendizaje / portafolio frontend con Angular. La API de clima pertenece a OpenWeatherMap y está sujeta a sus términos de uso.
