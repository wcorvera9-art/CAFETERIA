# ☕ Mi Cafetería — App de Ventas

App PWA (Progressive Web App) para registrar ventas diarias y ver resúmenes mensuales.

---

## 📦 Archivos incluidos

```
cafeteria-app/
├── index.html        ← La aplicación completa
├── manifest.json     ← Configuración de la app
├── sw.js             ← Soporte offline
├── icon-192.png      ← Ícono de la app
├── icon-512.png      ← Ícono grande
└── README.md         ← Este archivo
```

---

## 🚀 Cómo publicarla en Netlify (GRATIS)

### Paso 1 — Crear cuenta
1. Ve a **netlify.com**
2. Haz clic en **"Sign up"** → entra con tu correo o Google

### Paso 2 — Subir los archivos
1. Una vez dentro, verás un panel que dice **"Sites"**
2. En la parte inferior hay una zona que dice **"drag and drop your site folder here"**
3. Arrastra la **carpeta completa** `cafeteria-app` a esa zona
4. Netlify la sube automáticamente en segundos

### Paso 3 — Obtener el link
1. Netlify te da un link tipo: `https://nombre-aleatorio.netlify.app`
2. Puedes cambiar ese nombre en **Site settings → Change site name**
   - Ejemplo: `https://micafeteria-ventas.netlify.app`

### Paso 4 — Compartir con tu cliente
- Envía el link por WhatsApp
- El cliente lo abre en su celular (Chrome o Safari)

---

## 📱 Cómo instala el cliente la app en su celular

### Android (Chrome):
1. Abrir el link en Chrome
2. Aparece un banner abajo que dice **"Instalar"** → tocar
3. La app aparece en la pantalla de inicio como cualquier app

### iPhone (Safari):
1. Abrir el link en Safari (importante: no Chrome en iPhone)
2. Tocar el botón **Compartir** (cuadrado con flecha)
3. Seleccionar **"Agregar a pantalla de inicio"**
4. Tocar **"Agregar"**

---

## ✏️ Personalizar el nombre

Si quieres cambiar "Mi Cafetería" por el nombre real del negocio:

1. Abre `index.html` con el Bloc de notas
2. Busca y reemplaza `Mi Cafetería` con el nombre real
3. Haz lo mismo en `manifest.json`
4. Vuelve a subir los archivos a Netlify

---

## 💾 ¿Dónde se guardan los datos?

Los datos (ventas, productos, historial) se guardan en el navegador del celular del cliente. Son privados y persistentes — no se borran al cerrar la app.

**Importante:** si el cliente borra los datos del navegador o cambia de celular, los datos se pierden. Para mayor seguridad, se puede hacer una captura de pantalla del resumen mensual al final de cada mes.

---

## 🔧 Soporte

Cualquier cambio o mejora a la app puede realizarse con Claude en claude.ai.
