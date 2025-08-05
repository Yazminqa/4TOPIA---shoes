# 4TOPIA SHOES - Landing Page de Zapatillas Urbanas

Una landing page moderna y responsiva para la venta de zapatillas urbanas, diseñada con un enfoque minimalista y optimizada para conversiones.

## 🚀 Características

- **Diseño Moderno**: Interfaz limpia y minimalista con acentos en azul pastel
- **Totalmente Responsiva**: Optimizada para desktop, tablet y móvil
- **Sin Login/Carrito**: Enfoque directo en conversión vía WhatsApp
- **Scroll Suave**: Navegación fluida entre secciones
- **Animaciones**: Transiciones suaves y efectos visuales
- **Optimizada para SEO**: Estructura semántica y meta tags

## 🎨 Paleta de Colores

La landing page utiliza una paleta de colores azul pastel moderna:
- **Azul Principal**: #3498db (azul vibrante)
- **Azul Oscuro**: #2980b9 (para hover y variaciones)
- **Azul Muy Oscuro**: #1f5f8b (para gradientes)
- **Gris Azulado**: #2c3e50 (para textos principales)
- **Gris Claro**: #5a6c7d (para textos secundarios)
- **Azul Pastel**: #e8f4fd, #f0f8ff, #f8fbfd (para fondos)

## 📱 Secciones Incluidas

### 1. Home (Inicio)
- Imagen hero llamativa
- Título impactante
- Botón CTA que lleva a modelos
- Diseño en grid responsivo

### 2. Modelos
- Galería de productos con cards
- Imagen, nombre, descripción y precio
- Botón "Comprar por WhatsApp" con mensaje prellenado
- Animaciones de entrada

### 3. Formas de Pago y Envíos
- Métodos de pago con íconos
- Opciones de envío detalladas
- Información de costos y tiempos

### 4. Contacto
- Información de contacto
- Botón principal de WhatsApp
- Links a redes sociales

## 🛠️ Instalación y Uso

1. **Descargar archivos**:
   ```
   index.html
   styles.css
   script.js
   ```

2. **Abrir en navegador**:
   - Simplemente abre `index.html` en tu navegador
   - O usa un servidor local para desarrollo

3. **Personalizar contenido**:
   - Edita el HTML para cambiar textos e imágenes
   - Modifica el CSS para ajustar colores y estilos
   - Actualiza el JavaScript para funcionalidades específicas

## 🎨 Personalización

### Cambiar Colores
En `styles.css`, modifica las variables de color:
```css
/* Color principal (azul) */
#3498db

/* Color secundario (azul oscuro) */
#2980b9

/* Color de texto principal */
#2c3e50

/* Color WhatsApp */
#25d366
```

### Cambiar Número de WhatsApp
En `script.js`, línea 58:
```javascript
const phoneNumber = '5491112345678'; // Cambiar por tu número
```

### Agregar/Quitar Modelos
En `index.html`, sección "models-grid":
```html
<div class="model-card">
    <div class="model-image">
        <img src="URL_DE_LA_IMAGEN" alt="Nombre del Modelo">
    </div>
    <div class="model-info">
        <h3>Nombre del Modelo</h3>
        <p>Descripción del modelo</p>
        <div class="model-price">$Precio</div>
        <button class="whatsapp-button" onclick="openWhatsApp('Nombre del Modelo', 'Precio')">
            <i class="fab fa-whatsapp"></i>
            Comprar por WhatsApp
        </button>
    </div>
</div>
```

### Cambiar Imágenes
Reemplaza las URLs de Unsplash por tus propias imágenes:
- Hero image: Línea 42 en `index.html`
- Modelos: Cada `<img>` en la sección modelos

## 📱 Responsive Design

La landing page está optimizada para:
- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Móvil**: < 768px

### Breakpoints principales:
```css
@media (max-width: 768px) {
    /* Estilos para tablet y móvil */
}

@media (max-width: 480px) {
    /* Estilos específicos para móvil */
}
```

## 🔧 Funcionalidades JavaScript

### Navegación Móvil
- Menú hamburguesa funcional
- Cierre automático al hacer click en enlaces

### Scroll Suave
- Navegación fluida entre secciones
- Header que se oculta/muestra al hacer scroll

### Botones WhatsApp
- Mensaje prellenado con modelo y precio
- Apertura en nueva pestaña

### Animaciones
- Entrada de elementos al hacer scroll
- Hover effects en cards y botones

## 📊 Optimizaciones Incluidas

- **Lazy Loading**: Para imágenes (preparado)
- **Preload**: De imágenes críticas
- **Error Handling**: Para imágenes que no cargan
- **Performance**: Código optimizado y minificado
- **SEO**: Meta tags y estructura semántica

## 🎯 Métricas de Conversión

La landing page está diseñada para maximizar conversiones:
- **CTA prominente** en hero section
- **Botones WhatsApp** en cada producto
- **Información clara** de precios y envíos
- **Múltiples puntos de contacto**

## 🔄 Actualizaciones Futuras

Funcionalidades que se pueden agregar:
- [ ] Selector de talles
- [ ] Galería de imágenes por producto
- [ ] Filtros por marca/precio
- [ ] Chat en vivo
- [ ] Integración con Instagram
- [ ] Sistema de reviews

## 📞 Soporte

Para personalizaciones específicas o consultas:
- Revisa los comentarios en el código
- Modifica las variables CSS para cambios rápidos
- Usa las funciones JavaScript como base para nuevas funcionalidades

## 📄 Licencia

Este proyecto es de uso libre para fines comerciales y personales.

---

**¡Listo para usar!** Solo personaliza el contenido y sube a tu hosting preferido. 