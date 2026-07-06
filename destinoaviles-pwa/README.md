# Destino Avilés - PWA

Aplicación web progresiva (PWA) de la guía turística de Avilés.

## Instrucciones de instalación

### 1. Generar iconos
1. Abre `generate-icons.html` en tu navegador
2. Haz clic en cada botón "Descargar" para guardar los iconos
3. Guarda los archivos en la carpeta `icons/`

### 2. Probar localmente
```bash
# Usando Python
python -m http.server 8000

# Usando Node.js
npx serve .
```

Luego abre http://localhost:8000 en tu navegador.

### 3. Instalar en Android
1. Abre la URL en Chrome (u otro navegador compatible)
2. Toca el menú (tres puntos) → "Instalar aplicación" o "Añadir a pantalla de inicio"
3. Sigue las instrucciones

### 4. Desplegar online (opcional)
Para que la PWA funcione correctamente, necesitas alojarla en un servidor HTTPS.

Opciones gratuitas:
- **GitHub Pages**: Sube la carpeta a un repositorio
- **Netlify**: Arrastra y suelta la carpeta
- **Vercel**: Conecta tu repositorio de GitHub

## Estructura del proyecto

```
destinoaviles-pwa/
├── index.html          # Página principal
├── manifest.json       # Manifiesto PWA
├── service-worker.js   # Service Worker para offline
├── generate-icons.html # Generador de iconos
├── icons/              # Iconos de la aplicación
├── screenshots/        # Capturas para el manifiesto
└── README.md           # Este archivo
```

## Funcionalidades

- PWA instalable desde el navegador
- Navegación por secciones (Inicio, Eventos, Cultura, Gastronomía, Mapa)
- Soporte offline básico
- Diseño responsive
- Splash screen personalizado
- Banner de instalación

## Tecnologías

- HTML5 / CSS3 / JavaScript vanilla
- Service Workers API
- Web App Manifest
