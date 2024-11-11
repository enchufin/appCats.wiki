# Testing con Playwright de mi App de Gatitos en React

## Índice

1. [Instalación de Playwright](#1-instalación-de-playwright)
2. [Configuración de Playwright](#2-configuración-de-playwright)
3. [Renombrar el archivo de configuración](#3-renombrar-el-archivo-de-configuración)
4. [Modificar el archivo de ejemplo](#4-modificar-el-archivo-de-ejemplo)
5. [Escribir el test](#5-escribir-el-test)
6. [Ejecutar la aplicación](#6-ejecutar-la-aplicación)
7. [Ejecutar los tests](#7-ejecutar-los-tests)
8. [Notas adicionales](#8-notas-adicionales)

## 1. Instalación de Playwright

Para comenzar, abre una terminal en la raíz de tu proyecto y ejecuta el siguiente comando:

```bash
npx create-playwright@latest
```

Este comando iniciará un asistente interactivo que te guiará a través de la configuración inicial de Playwright.

## 2. Configuración de Playwright

Durante la instalación, se te harán varias preguntas. Aquí están las opciones recomendadas:

1. Elige el lenguaje de programación (JavaScript o TypeScript).
2. Nombre del directorio de tests (por defecto es `tests` o `e2e`).
3. Añadir un flujo de trabajo de GitHub Actions (opcional).
4. Instalar los navegadores de Playwright (sí).

## 3. Renombrar el archivo de configuración

Después de la instalación, renombra el archivo `playwright.config.js` a `playwright.config.cjs`:

```bash
mv playwright.config.js playwright.config.cjs
```

Este cambio es necesario para que Node.js reconozca los imports de ES modules.

## 4. Modificar el archivo de ejemplo

Playwright crea un archivo de ejemplo `example.spec.js`. Renómbralo a `cat-app.spec.js` y modifica su contenido para usar `import` en lugar de `require`:

```bash
mv tests/example.spec.js tests/cat-app.spec.js
```

## 5. Escribir el test

Ahora, edita `tests/cat-app.spec.js` con el código de tu test:

```javascript
import { test, expect } from '@playwright/test';

const CAT_PREFIX_IMAGE_URL = 'https://cataas.com/cat/';
const LOCALHOST_URL = 'http://localhost:5173/';

test('app shows random facts and images', async ({ page }) => {
  await page.goto(LOCALHOST_URL);

  const text = page.getByRole('paragraph');
  const image = page.getByRole('img');

  const textContent = await text.textContent();
  const imageSrc = await image.getAttribute('src');

  await expect(textContent?.length).toBeGreaterThan(0);
  await expect(imageSrc?.startsWith(CAT_PREFIX_IMAGE_URL)).toBeTruthy();
});
```

## 6. Ejecutar la aplicación

Antes de ejecutar los tests, asegúrate de que tu aplicación de React esté corriendo en `http://localhost:5173/`:

```bash
npm run dev
```

## 7. Ejecutar los tests

Finalmente, ejecuta los tests con el siguiente comando:

```bash
npx playwright test
```

Playwright ejecutará los tests en varios navegadores (Chrome, Firefox, y Safari) por defecto.

## 8. Notas adicionales

1. Si estás usando TypeScript, asegúrate de que tu `tsconfig.json` esté configurado correctamente para soportar los imports de ES modules.

2. Si encuentras problemas con los imports, puedes necesitar añadir `"type": "module"` a tu `package.json`.

3. Playwright crea un directorio `.playwright` en tu proyecto. Este directorio contiene los navegadores instalados y no debe ser incluido en tu control de versiones.

4. Los resultados de los tests se mostrarán en la consola. Playwright también genera un reporte HTML que puedes ver con `npx playwright show-report`.

5. Si necesitas depurar los tests, puedes usar el modo de depuración de Playwright con `npx playwright test --debug`.

Recuerda que para que los tests pasen, tu aplicación debe estar corriendo y accesible en la URL especificada (`http://localhost:5173/` en este caso). Asegúrate de que tu aplicación esté mostrando un párrafo con texto (el hecho sobre gatos) y una imagen cuya URL comience con `https://cataas.com/cat/`.

Este documento Markdown proporciona una guía paso a paso para configurar y ejecutar tests con Playwright en tu aplicación de gatitos en React. Puedes guardarlo como `playwright-testing-guide.md` en tu proyecto para futuras referencias.