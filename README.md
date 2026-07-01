# HidroSmart Unificado

Esta carpeta une la interfaz web y el contenedor movil en un solo proyecto.
La fuente principal de la interfaz vive en `src/app` y se ejecuta como web con Vite. Para movil, Expo genera un bundle de esa misma web y lo carga en `src/native` mediante `react-native-webview`.

## Instalacion

```bash
npm install
```

## Ejecutar web en computador

```bash
npm run web
```

Tambien funciona:

```bash
npm run dev
```

## Ejecutar movil en celular

```bash
npm run mobile:start
```

Luego abre el QR con Expo Go. Para Android directo:

```bash
npm run android
```

Para iOS:

```bash
npm run ios
```

## Estructura

- `src/app`: interfaz compartida de HidroSmart.
- `src/native`: capa nativa minima para celular.
- `scripts/prepare-web-bundle.mjs`: compila la web local y genera `src/native/webBundle.js` para el WebView.

El objetivo es modificar la interfaz una sola vez en `src/app` y reutilizarla tanto en navegador como en movil.
