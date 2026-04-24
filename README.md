# 🚀 Proyecto: AstroLofi

<p align="center">
  <img src="./public/images/astrolofi-space.jpg" alt="AstroLofi Preview" width="100%">
</p>

## 🎯 Objetivo
Landing web interactiva que ofrece una experiencia Lofi inmersiva. Cuenta con temas visuales dinámicos (vídeos de fondo sincronizados), reproducción múltiple de música desde YouTube, modo de pantalla completa y una interfaz de usuario que se oculta automáticamente (Idle UI) para maximizar la inmersión.

---

## ✨ Características Principales

- **Temas Dinámicos:** Múltiples temas (Rain, Fireplace, Cyberpunk, Space) con vídeos de fondo interactivos e imágenes de respaldo.
- **Reproductor Musical Avanzado:** 
  - Listas de reproducción de YouTube con múltiples canciones por tema.
  - Controles de reproducción: Bucle (Loop), Aleatorio (Shuffle), Siguiente/Anterior.
  - Control de volumen interactivo con botón rápido de Silenciar (Mute).
  - Barra de progreso interactiva con visualización dinámica de tiempo (soporta formato H:MM:SS).
- **Sincronización Inteligente:** El vídeo de fondo se pausa si la música es pausada, reduciendo la distracción. También transiciona de manera fluida entre vídeos al cambiar de tema.
- **Modo Inmersivo (Idle UI):** La interfaz desaparece automáticamente tras 3 segundos de inactividad del ratón para no interferir con los fondos animados.
- **Accesibilidad:** Botón dedicado para desactivar el vídeo de fondo si consume demasiados recursos o resulta molesto, mostrando en su lugar una imagen estática elegante.

---

## 🧩 Arquitectura por Componentes

### 🎨 Background (`Background.astro`)
- **Responsabilidad:** Renderizar y controlar el vídeo o la imagen de fondo según el tema activo y el estado de la aplicación.
- **Lógica Avanzada:** Escucha eventos de reproducción musical para pausar el vídeo, y eventos de accesibilidad para ocultar el vídeo y mostrar imágenes estáticas como respaldo de carga o ahorro de recursos.

### 🎛️ ThemeSelector (`ThemeSelector.astro`)
- **Responsabilidad:** Cambiar el tema activo.
- **Flujo:** Despacha el evento `theme-changed`, actualizando el CSS y activando la carga de un nuevo vídeo y lista de reproducción.

### 🎧 Player (`Player.astro`)
- **Responsabilidad:** Controlar la reproducción de listas de música mediante la YouTube Iframe API.
- **Controles:** Progreso, Volumen, Mute, Bucle, Aleatorio.
- **Sincronización:** Despacha `music-state-changed` de manera inteligente para que el componente `Background` reaccione (evitando parpadeos entre canciones).

### 🖥️ FullscreenButton (`FullscreenButton.astro`)
- **Responsabilidad:** Agrupar los controles de esquina inferior derecha.
- **Controles:** Activar/Desactivar modo Pantalla Completa del navegador y el Toggle de accesibilidad del vídeo de fondo.

### 🧱 Layout (`Layout.astro`)
- **Responsabilidad:** Estructura global, inyección de metadatos (favicon) y lógica centralizada del **Modo Inmersivo (Idle UI)** (ocultando los controles globalmente si no hay interacción).

### 📄 Index (`index.astro`)
- **Responsabilidad:** Ensamblaje de componentes y carga inicial del tema por defecto.

---

## 🔁 Flujo de Datos y Eventos (Global State)

La comunicación entre componentes aislados se maneja mediante el **Sistema de Eventos Nativos del Navegador** (`window.dispatchEvent(new CustomEvent(...))`):

1. **`theme-changed`**: Cambia las listas de reproducción, fondo estático, y vídeo activo.
2. **`music-state-changed`**: Informa si la música está sonando o pausada. Pausa el vídeo de fondo.
3. **`video-enabled-toggled`**: Activa o desactiva por completo el vídeo de fondo a preferencia del usuario.

---

## ⚠️ Reglas del Sistema y Arquitectura

- **No usar librerías de Estado Global complejo** (como Redux o Zustand); los `CustomEvents` nativos mantienen el sistema ligero y altamente acoplable.
- **No recargar la página** para los cambios de temas ni listas de reproducción. Todo es SPA-like reactivo en Vanilla JS dentro de Astro.
- **YouTube Iframe API** se mantiene encapsulada de manera estricta dentro de `Player.astro`.
- **Transiciones limpias**: Se debe asegurar que no haya parpadeos o saltos abruptos de imágenes mientras cargan los nuevos vídeos mp4.