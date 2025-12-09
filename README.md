# 🌐 TRADMX - Agencia de Traducción Certificada

Sitio web moderno y profesional para servicios de traducción certificada en México.

## 📁 Estructura del Proyecto

```
tradmx-website/
│
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos CSS
├── js/
│   └── main.js         # JavaScript
└── images/             # Carpeta para imágenes (vacía por ahora)
```

## 🚀 Guía de Instalación en Visual Studio Code

### Paso 1: Descargar e instalar Visual Studio Code
1. Ve a https://code.visualstudio.com/
2. Descarga e instala VS Code para tu sistema operativo

### Paso 2: Instalar extensiones recomendadas
Abre VS Code y instala estas extensiones:
1. **Live Server** (Ritwick Dey) - Para ver cambios en tiempo real
2. **HTML CSS Support** - Para autocompletado de CSS
3. **Prettier** - Para formatear código automáticamente

#### Cómo instalar extensiones:
1. Haz clic en el ícono de extensiones (cuadrado con 4 cuadros) en la barra lateral izquierda
2. Busca "Live Server"
3. Haz clic en "Install"
4. Repite para las otras extensiones

### Paso 3: Abrir el proyecto
1. Descarga la carpeta `tradmx-website`
2. En VS Code: `Archivo` → `Abrir carpeta...`
3. Selecciona la carpeta `tradmx-website`

### Paso 4: Ver el sitio web
1. Abre el archivo `index.html`
2. Haz clic derecho en el editor
3. Selecciona "Open with Live Server"
4. ¡Tu navegador se abrirá automáticamente con el sitio web!

## ✏️ Cómo Editar el Sitio Web

### Cambiar colores
Abre `css/styles.css` y modifica las variables en la sección `:root`:

```css
:root {
    --brand-lavender: #d6bdf2;  /* Color lavanda */
    --brand-pink: #f7d6e0;      /* Color rosa */
    --brand-blue: #a8c7e3;      /* Color azul */
    --brand-text: #4a4a4a;      /* Color del texto */
}
```

### Cambiar textos
Abre `index.html` y busca el texto que quieres cambiar. Ejemplo:

```html
<!-- Para cambiar el título principal -->
<h1>Traducciones certificadas con validez oficial en todo México</h1>
```

### Cambiar teléfono y email
Busca en `index.html` y reemplaza:
- `+52 1 123 456 7890` por tu teléfono real
- `hola@tradmx.com` por tu email real

### Cambiar imagen del hero
En `css/styles.css`, busca `.hero-bg` y cambia la URL:

```css
.hero-bg {
    background-image: url('ruta/a/tu/imagen.jpg');
}
```

### Agregar enlaces de redes sociales
En `index.html`, busca la sección "Síguenos" y reemplaza `#` por tus URLs reales:

```html
<a href="https://linkedin.com/company/tu-empresa" aria-label="LinkedIn">
<a href="https://facebook.com/tu-pagina" aria-label="Facebook">
<a href="https://instagram.com/tu-usuario" aria-label="Instagram">
```

## 🎨 Características del Sitio

- ✅ **Responsive Design** - Se adapta a móviles, tablets y escritorio
- ✅ **Navegación sticky** - El menú permanece visible al hacer scroll
- ✅ **Menú móvil** - Navegación hamburguesa para pantallas pequeñas
- ✅ **Animaciones suaves** - Transiciones elegantes en botones y hover
- ✅ **Scroll suave** - Navegación fluida entre secciones
- ✅ **Instagram incluido** - Ícono de Instagram agregado en redes sociales

## 📱 Redes Sociales Incluidas

El sitio incluye íconos para:
- LinkedIn
- Facebook
- Instagram (✨ NUEVO)

## 🔧 Personalización Avanzada

### Agregar una nueva sección
1. Crea el HTML en `index.html`:
```html
<section id="mi-seccion" class="section-padding">
    <div class="container">
        <h2 class="section-title">Mi Nueva Sección</h2>
        <!-- Tu contenido aquí -->
    </div>
</section>
```

2. Agrega estilos en `css/styles.css`:
```css
.mi-seccion {
    background-color: #f9fafb;
}
```

### Agregar funcionalidad con JavaScript
Edita `js/main.js` para agregar nuevas funcionalidades como:
- Validación de formularios
- Animaciones personalizadas
- Carga dinámica de contenido

## 📞 Información de Contacto

Actualiza estos datos en el sitio:
- **Email:** hola@tradmx.com → TU EMAIL
- **Teléfono:** +52 1 123 456 7890 → TU TELÉFONO
- **WhatsApp:** https://wa.me/5211234567890 → TU WHATSAPP
- **Ubicación:** Ciudad de México, México → TU UBICACIÓN

## 🎯 Tips para VS Code

### Atajos útiles:
- `Ctrl + S` (Windows/Linux) o `Cmd + S` (Mac) - Guardar archivo
- `Ctrl + /` - Comentar/descomentar línea
- `Alt + Z` - Activar/desactivar ajuste de línea
- `Ctrl + B` - Mostrar/ocultar barra lateral
- `Ctrl + Shift + P` - Abrir paleta de comandos

### Formatear código automáticamente:
1. Selecciona todo el código: `Ctrl + A`
2. Formatea: `Shift + Alt + F`

## 🌐 Publicar tu Sitio Web

Para publicar tu sitio web, puedes usar:

1. **GitHub Pages** (Gratis)
   - Sube tu código a GitHub
   - Activa GitHub Pages en configuración

2. **Netlify** (Gratis)
   - Arrastra la carpeta a netlify.com
   - Tu sitio estará en línea en segundos

3. **Hosting tradicional**
   - Sube los archivos por FTP
   - Coloca todo en la carpeta `public_html`

## 🆘 Soporte

Si tienes problemas:
1. Verifica que Live Server esté instalado
2. Asegúrate de que la estructura de carpetas sea correcta
3. Revisa la consola del navegador (F12) para ver errores
4. Verifica que los archivos CSS y JS estén enlazados correctamente

## 📝 Licencia

Este proyecto es de uso libre para TRADMX.

---

**¡Listo para empezar! 🚀**

Si necesitas ayuda adicional, consulta la documentación de:
- HTML: https://developer.mozilla.org/es/docs/Web/HTML
- CSS: https://developer.mozilla.org/es/docs/Web/CSS
- JavaScript: https://developer.mozilla.org/es/docs/Web/JavaScript
