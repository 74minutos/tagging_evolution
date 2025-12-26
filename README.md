# 🎮 La Evolución del Tagging

Curso interactivo y gamificado para aprender Google Tag Manager (GTM) de forma práctica y divertida.

## 📋 Descripción

"La Evolución del Tagging" es un juego educativo interactivo diseñado para enseñar Google Tag Manager desde cero. A través de misiones, mini-juegos y desafíos, los estudiantes aprenden conceptos clave de tracking, dataLayer, triggers, variables, tags y QA.

## 🎯 Características

- **3 Bloques completos de contenido**:
  - **Bloque 1**: Tu primer día en la agencia (Fundamentos de GTM)
  - **Bloque 2**: El lenguaje secreto de los eventos (DataLayer, Triggers, Variables, Tags)
  - **Bloque 3**: El ojo que todo lo ve (Verificación y QA)

- **Sistema de gamificación**:
  - Sistema de XP y niveles
  - 14 logros desbloqueables
  - HUD con avatar y barra de progreso
  - Notificaciones animadas

- **Mini-juegos interactivos**:
  - Diálogos estilo RPG
  - Drag & drop
  - Quizzes multi-opción
  - Selección múltiple
  - Debugging challenges
  - Boss fights

- **Animaciones educativas**:
  - Canvas animados con personajes
  - Visualizaciones de conceptos (cadena de montaje, dataLayer, etc.)
  - Efectos visuales y feedback inmediato

- **Modo Profesor**:
  - Navegación rápida entre secciones
  - Dev Tools para testing
  - Recursos descargables (PDFs de presentaciones)
  - Guía completa del profesor

## 🚀 Instalación y Uso

### Requisitos previos
- Ninguno! Es un proyecto HTML/CSS/JavaScript puro
- Solo necesitas un navegador web moderno

### Ejecución local

1. **Clona o descarga el proyecto**

2. **Abre con un servidor HTTP local** (recomendado para evitar problemas de CORS):
   ```bash
   # Opción 1: Python
   python3 -m http.server 8000
   
   # Opción 2: Node.js (npx)
   npx http-server -p 8000
   
   # Opción 3: PHP
   php -S localhost:8000
   ```

3. **Abre en el navegador**:
   ```
   http://localhost:8000/index.html
   ```

### Modo Profesor

Para activar el Modo Profesor:
- Presiona `T` en cualquier momento
- O usa el botón flotante en la parte superior

**Atajos de teclado**:
- `T` - Activar/desactivar Modo Profesor
- `D` - Abrir Dev Tools (navegación rápida)
- `P` - Vista Proyector (texto grande para presentaciones)
- `M` - Menú de navegación
- `←` `→` - Navegar entre secciones
- `Espacio` - Pausar/reanudar

Consulta `GUIA_PROFESOR.md` para más detalles.

## 📁 Estructura del Proyecto

```
evolution-of-tagging/
├── index.html              # Página principal con todo el contenido
├── README.md               # Este archivo
├── GUIA_PROFESOR.md        # Guía completa para profesores
│
├── css/
│   └── main.css            # Estilos globales
│
├── js/
│   ├── main.js             # Navegación y lógica principal
│   ├── canvas.js           # Animaciones canvas
│   ├── game-system.js      # Sistema de XP, niveles y logros
│   ├── minigames.js        # Mini-juegos del Bloque 1
│   ├── bloque2-minigames.js    # Mini-juegos del Bloque 2
│   ├── bloque3-minigames.js    # Mini-juegos del Bloque 3
│   └── secretos-checklist.js   # Secciones especiales
│
├── content-theory.js       # Contenido teórico (modales)
│
└── slides/
    ├── EDEM - GTM I-2.pdf  # Presentación GTM I
    └── EDEM - GTM II-2.pdf # Presentación GTM II
```

## 🎓 Contenido del Curso

### Bloque 1: Tu primer día en la agencia
- Introducción a GTM y su historia
- Los 3 pilares de GTM (Tags, Triggers, Variables)
- GTM en el ecosistema digital
- Tu primer evento
- Beneficios estratégicos
- Secretos que nadie te cuenta

**Logros**: "Primer día", "Junior Wizard", "Sobreviviente del caos inicial"

### Bloque 2: El lenguaje secreto de los eventos
- Anatomía de un evento en GTM
- DataLayer y su importancia
- Tipos de Triggers
- Variables (Built-in, DataLayer, Custom JavaScript)
- Tags y su configuración
- Debugging y QA
- Estrategia y naming conventions
- Checklist de implementación

**Logros**: "DataLayer Master", "Constructor de triggers", "Implementador responsable"

### Bloque 3: El ojo que todo lo ve
- Por qué validar es clave
- Herramientas esenciales de QA (Preview, DevTools, DebugView, Tag Assistant)
- Validación cruzada
- Validar en diferentes entornos
- QA + Marketing
- Auditoría de implementaciones

**Logros**: "Maestro de las herramientas", "Cazador de bugs", "QA Master"

## 🎨 Tecnologías Utilizadas

- **HTML5** - Estructura
- **CSS3** - Estilos y animaciones
- **JavaScript (ES6+)** - Lógica y mini-juegos
- **Canvas API** - Animaciones y visualizaciones
- **LocalStorage** - Persistencia de progreso

## 📊 Progreso del Proyecto

- ✅ Bloque 1 completo
- ✅ Bloque 2 completo
- ✅ Bloque 3 completo
- ✅ Sistema de gamificación
- ✅ Modo Profesor
- ✅ Todas las animaciones canvas
- ✅ 14 logros implementados
- ✅ Dev Tools para navegación

## 🔄 Versiones

### Versión Actual (HTML/CSS/JS puro)
- Juego completamente funcional
- Sin dependencias externas
- Fácil de desplegar
- Compatible con todos los navegadores modernos

### Versión Anterior (React + Vite)
Archivada en `../evolution-of-tagging-backup/`
- Proyecto original en React + TypeScript
- Usaba p5.js para animaciones
- Más complejo de mantener
- **Nota**: Esta versión ya no se mantiene

## 📝 Notas de Desarrollo

- **Versiones de archivos**: Los scripts usan parámetros `?v=X` para forzar actualización del navegador
- **Progreso guardado**: El progreso del estudiante se guarda automáticamente en `localStorage`
- **Responsive**: El diseño se adapta a diferentes tamaños de pantalla
- **Accesibilidad**: Atajos de teclado y controles accesibles

## 🤝 Contribuir

Este es un proyecto educativo. Si encuentras errores o tienes sugerencias:
1. Documenta el problema claramente
2. Si es posible, incluye capturas de pantalla
3. Indica en qué sección/bloque ocurre

## 📄 Licencia

Proyecto educativo para EDEM - Escuela de Empresarios.

## 👨‍🏫 Autor

Desarrollado para el curso de Google Tag Manager en EDEM.

---

**¡Disfruta aprendiendo GTM de forma interactiva! 🎮🚀**
