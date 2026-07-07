# Meridional Talento - GitHub Pages + Google Apps Script

## Archivos
- `index.html`: web completa con administración, creación de postulaciones, test y carga de CV.
- `apps-script/Code.gs`: backend para enviar correo con el CV adjunto.

## 1. Crear Apps Script
1. Ir a https://script.google.com
2. Crear proyecto nuevo.
3. Pegar el contenido de `apps-script/Code.gs`.
4. Guardar.
5. Ir a **Implementar > Nueva implementación**.
6. Tipo: **Aplicación web**.
7. Ejecutar como: **Yo**.
8. Acceso: **Cualquier usuario**.
9. Autorizar permisos.
10. Copiar la URL terminada en `/exec`.

## 2. Conectar la web
Abrir `index.html` y buscar:

```js
APPS_SCRIPT_URL: ''
```

Pegar la URL:

```js
APPS_SCRIPT_URL: 'https://script.google.com/macros/s/XXXXX/exec'
```

## 3. Subir a GitHub
1. Crear repositorio, por ejemplo `meridional-talento`.
2. Subir `index.html`.
3. Ir a **Settings > Pages**.
4. Source: `Deploy from a branch`.
5. Branch: `main`, folder `/root`.
6. Guardar.

La web quedará en:

```txt
https://TU-USUARIO.github.io/meridional-talento/
```

## 4. Uso
1. Entrar a la web.
2. Administración > configurar ciudades, correos y test.
3. Postulaciones > crear postulación.
4. Copiar link.
5. Compartir link al postulante.
6. El postulante completa datos, test y adjunta CV.
7. Llega correo a Valor Humano y líder de ciudad con CV adjunto.

## Importante
- GitHub Pages no guarda datos en servidor. La base visible en la web queda en `localStorage` del navegador administrativo.
- El correo real lo envía Apps Script.
- No solicita RUT ni datos sensibles en etapa 1.
- Tamaño máximo de CV configurado en 8 MB.
