# 🎓 Guía del Profesor - La Evolución del Tagging

## 🚀 Inicio Rápido para Clase Presencial

### Preparación (5 min antes de clase)

1. **Abre el proyecto con un servidor HTTP local**:
   ```bash
   python3 -m http.server 8000
   ```
2. **Abre en navegador**: `http://localhost:8000/index.html`
3. **Presiona `T`** para activar el Modo Presentador
4. **Presiona `D`** para abrir Dev Tools (navegación rápida)
5. **Presiona `P`** para activar Vista Proyector (opcional, texto más grande)
6. Listo para comenzar 🎉

---

## ⌨️ Atajos de Teclado (Memorízalos!)

### Esenciales
- **`T`** - Toggle Modo Presentador (on/off)
- **`D`** - Abrir Dev Tools (⚠️ solo disponible en Modo Profesor)
- **`P`** - Toggle Vista Proyector (texto grande)
- **`M`** - Abrir/Cerrar Menú de navegación
- **`Espacio`** - Pausar/Reanudar (útil para hacer preguntas)

### Navegación
- **`←`** - Sección anterior
- **`→`** - Sección siguiente
- **`1`** y **`2`** - Elegir opciones rápidamente (en decisiones)

---

## 🎯 Modo Presentador

### ¿Qué hace?

Cuando activas el Modo Presentador (`T`), aparece una **barra superior** con:

```
[◄ Anterior] [⏸ Pausar] [Siguiente ►] | [☰ Menú] [🖥 Proyector] [🔧 Dev Tools]
```

### Controles Principales

1. **Anterior / Siguiente**: Navega entre secciones sin hacer scroll
2. **Pausar**: Congela la pantalla para hacer preguntas (aparece "⏸ PAUSADO")
3. **Menú**: Acceso rápido a todos los capítulos y recursos
4. **Proyector**: Aumenta el tamaño del texto automáticamente
5. **Dev Tools**: Panel de navegación rápida para testing

### 🔧 Dev Tools Panel (Solo Modo Profesor)

El panel de Dev Tools (`D`) te permite **saltar directamente** a cualquier sección del juego.

**⚠️ Importante**: 
- Solo disponible cuando el **Modo Profesor** está activo
- Los estudiantes NO pueden acceder a este panel
- Si presionas `D` sin estar en Modo Profesor, aparece un mensaje en consola

**Bloques disponibles**:
- 🎮 **Bloque 1**: Introducción, RPG, teoría, misiones, quiz, secretos
- 🗣️ **Bloque 2**: Teoría expandible, juegos de triggers/variables/tags, boss fight, checklist
- 👁️ **Bloque 3**: Herramientas QA, misiones de validación, boss fight final

**Uso**: Perfecto para:
- Revisar una sección específica antes de clase
- Saltar directamente a un mini-juego durante la presentación
- Demostrar una funcionalidad concreta
- Validar que todo funciona correctamente
- Hacer pruebas sin jugar todo el curso

---

## 📚 Estructura del Curso

### Bloque 1: Tu primer día en la agencia
**Duración**: ~45 min  
**Objetivo**: Entender qué es GTM, su historia y componentes básicos

#### Contenido:
1. **Bienvenida**: Animación de oficina con mentor
2. **RPG Dialogue**: Diálogo interactivo sobre "¿Qué es GTM?"
3. **Historia de GTM**: Timeline interactivo (2005-2024)
4. **Los 3 pilares**: Tags, Triggers, Variables
5. **Drag & Drop**: "Construye tu torre de control"
6. **Ecosistema digital**: Integración con GA4, Ads, etc.
7. **Tu primer evento**: Simulación de dataLayer.push
8. **Quiz final**: "La prueba del marketer"
9. **Secretos**: 6 cartas interactivas con mini-historias

**Logros**:
- 🏆 "Primer día" - Comenzar el curso
- 🧙 "Junior Wizard" - Completar el quiz
- 💪 "Sobreviviente del caos inicial" - Revelar todos los secretos

#### Notas para el Profesor:
- **Tip**: En el RPG, deja que los estudiantes fallen la primera vez. La retroalimentación es educativa.
- **Punto de pausa**: Después del drag & drop, pregunta: "¿Cuándo usarían un trigger vs una variable?"
- **Debate**: En "Secretos", pide que compartan cuál les sorprendió más

---

### Bloque 2: El lenguaje secreto de los eventos
**Duración**: ~60 min  
**Objetivo**: Dominar dataLayer, triggers, variables y tags

#### Contenido:
1. **Bienvenida**: Animación del dataLayer como contenedor central
2. **Teoría expandible**: Fundamentos (pop-ups con más info)
3. **Anatomía de un evento**: Estructura de dataLayer.push
4. **Juego 1**: Drag & Drop - Construye un dataLayer
5. **Tipos de Triggers**: Pageview, Click, Custom Event, Form, etc.
6. **Juego 2**: Multi-step - Construir un trigger completo
7. **Variables**: Built-in, DataLayer, Custom JavaScript
8. **Juego 3**: Selecciona la variable correcta para cada caso
9. **Tags**: GA4, Google Ads, Custom HTML
10. **Juego 4**: Configura un tag correctamente
11. **Debugging**: Preview Mode, Console, DebugView
12. **Juego 5**: Identifica y corrige errores
13. **Boss Fight**: Debugging challenge con evento roto
14. **Checklist**: 6 mini-tests de implementación

**Logros**:
- 📊 "DataLayer Master" - Completar juego de dataLayer
- 🔨 "Constructor de triggers" - Completar juego de triggers
- ✅ "Implementador responsable" - Completar checklist

#### Notas para el Profesor:
- **Importante**: Enfatiza que el dataLayer va ANTES del script de GTM
- **Demo en vivo**: Abre DevTools y muestra `dataLayer` en consola
- **Ejercicio**: Pide que escriban un dataLayer.push para su propio caso de uso
- **Boss Fight**: Explica cada error después de que lo encuentren

---

### Bloque 3: El ojo que todo lo ve
**Duración**: ~45 min  
**Objetivo**: Aprender a verificar y validar implementaciones

#### Contenido:
1. **Bienvenida**: Animación de cadena de montaje QA
2. **Por qué validar**: Casos reales de errores costosos
3. **Herramientas esenciales**:
   - GTM Preview Mode
   - Chrome DevTools
   - GA4 DebugView
   - Tag Assistant / Omnibug
4. **Misión 1**: Multiselección - Identificar herramientas correctas (3 de 7)
5. **Misión 2**: Encontrar evento fantasma
6. **Validación cruzada**: Web → GTM → GA4 → Reports
7. **Misión 3**: Seguir el rastro de un evento
8. **Entornos**: Dev, Staging, Production
9. **Misión 4**: Bug de staging
10. **QA + Marketing**: Naming conventions, documentación
11. **Boss Fight**: Auditoría de implementación (multiselección con distractores)

**Logros**:
- 🔍 "Maestro de las herramientas" - Completar Misión 1
- 🐛 "Cazador de bugs" - Completar todas las misiones
- 🏅 "QA Master" - Completar Boss Fight

#### Notas para el Profesor:
- **Demo en vivo**: Abre Preview Mode y muestra cómo debuggear
- **Ejercicio**: Pide que instalen Tag Assistant en Chrome
- **Boss Fight**: Los distractores son errores comunes. Explica por qué NO son problemas.
- **Tip**: Menciona que en producción, SIEMPRE usa Preview Mode primero

---

## 🎮 Sistema de Gamificación

### XP y Niveles
- **XP Total**: ~500 XP disponibles
- **Niveles**: 1-5
- **Cálculo**: Nivel = √(XP / 100) + 1

### Logros (14 totales)
1. **Primer día** (10 XP) - Comenzar el curso
2. **Junior Wizard** (30 XP) - Completar quiz Bloque 1
3. **Sobreviviente del caos inicial** (20 XP) - Revelar secretos
4. **DataLayer Master** (40 XP) - Juego dataLayer
5. **Constructor de triggers** (40 XP) - Juego triggers
6. **Implementador responsable** (30 XP) - Checklist completa
7. **Maestro de las herramientas** (50 XP) - Misión 1 Bloque 3
8. **Cazador de bugs** (40 XP) - Todas las misiones
9. **QA Master** (100 XP) - Boss Fight final

### Progreso Guardado
- El progreso se guarda automáticamente en `localStorage`
- Para **resetear un estudiante**: `localStorage.clear()` en consola

---

## 🎨 Animaciones Canvas

### Bloque 1 - Intro
- **Concepto**: Oficina de agencia digital
- **Personajes**: Apprentice (estudiante) + Mentor
- **Elementos**: Desks, laptops, posters, GTM logo flotante
- **Mensaje**: "¡Tu primer día!"

### Bloque 2 - DataLayer
- **Concepto**: DataLayer como contenedor central
- **Visual**: Array `[ ... ]` pulsante
- **Eventos**: Orbitando alrededor del dataLayer
- **Mensaje**: "El corazón del tracking"

### Bloque 3 - QA
- **Concepto**: Cadena de montaje con checkpoints
- **Elementos**: Cinta transportadora, 4 estaciones QA
- **Eventos**: Cajas moviéndose por la cinta
- **Checkpoints**: Preview, DevTools, DebugView, Tag Assistant
- **Mensaje**: "Cada evento pasa por verificación"

---

## 📊 Recursos Adicionales

### PDFs Descargables
En el menú lateral (`M`) encontrarás:
- 📊 **EDEM - GTM I-2.pdf**: Presentación completa Parte 1
- 📊 **EDEM - GTM II-2.pdf**: Presentación completa Parte 2

### Contenido Teórico (Modales)
Los pop-ups de teoría están en `content-theory.js`:
- Definiciones de GTM
- Ecosistema digital
- Beneficios estratégicos
- Guías completas de Variables, Triggers, Tags

---

## 🔧 Troubleshooting

### "No veo cambios después de actualizar"
1. **Hard refresh**: `Cmd + Shift + R` (Mac) o `Ctrl + Shift + R` (Windows)
2. **Cierra y reabre** el navegador
3. **Usa un servidor HTTP** en lugar de abrir el archivo directamente

### "El progreso no se guarda"
- Verifica que no estés en modo incógnito
- Comprueba que `localStorage` esté habilitado
- Para resetear: `localStorage.clear()` en consola

### "Las animaciones se ven raras"
- Asegúrate de que el canvas tenga suficiente espacio
- Prueba en pantalla completa (`F11`)
- Algunos navegadores antiguos pueden tener problemas (usa Chrome/Firefox/Edge moderno)

### "Un mini-juego no funciona"
1. Abre Dev Tools (`F12`)
2. Ve a la pestaña Console
3. Busca errores en rojo
4. Comparte el error para debugging

---

## 📝 Consejos Pedagógicos

### Antes de la Clase
- ✅ Prueba todo el flujo al menos una vez
- ✅ Ten preparadas capturas de GTM real para comparar
- ✅ Instala Tag Assistant en tu navegador para demos
- ✅ Prepara un sitio de ejemplo para mostrar Preview Mode

### Durante la Clase
- 🎯 **Pausa frecuentemente** para preguntas (tecla `Espacio`)
- 🤝 **Debate las decisiones**: ¿Por qué eligieron esa opción?
- 💡 **Relaciona con casos reales**: "Esto me pasó en el proyecto X..."
- 🎮 **Deja que fallen**: Los errores educativos son el mejor aprendizaje

### Después de la Clase
- 📧 Comparte el enlace para que practiquen en casa
- 📝 Sugiere ejercicios adicionales (crear su propio container)
- 🏆 Menciona los logros como motivación
- 🔄 Pide feedback para mejorar el contenido

---

## 🚀 Flujo de Clase Sugerido (3 horas)

### Hora 1: Bloque 1 (45 min) + Break (15 min)
- 0:00 - 0:05: Intro y activar Modo Presentador
- 0:05 - 0:15: Bienvenida + RPG + Historia
- 0:15 - 0:25: Los 3 pilares + Drag & Drop
- 0:25 - 0:35: Ecosistema + Primer evento
- 0:35 - 0:45: Quiz + Secretos
- **0:45 - 1:00: BREAK ☕**

### Hora 2: Bloque 2 (60 min)
- 1:00 - 1:10: Anatomía de eventos + DataLayer
- 1:10 - 1:20: Triggers (teoría + juego)
- 1:20 - 1:30: Variables (teoría + juego)
- 1:30 - 1:40: Tags (teoría + juego)
- 1:40 - 1:50: Debugging + Boss Fight
- 1:50 - 2:00: Checklist

### Hora 3: Bloque 3 (45 min) + Q&A (15 min)
- 2:00 - 2:10: Herramientas QA
- 2:10 - 2:30: Misiones 1-4
- 2:30 - 2:45: Boss Fight final
- **2:45 - 3:00: Q&A y cierre 🎉**

---

## 📞 Contacto y Soporte

Para preguntas o problemas con el curso:
- 📧 Revisa el README.md del proyecto
- 🐛 Abre DevTools (`F12`) para ver errores
- 📚 Consulta las presentaciones PDF en `/slides/`

---

**¡Disfruta enseñando GTM de forma interactiva! 🎮🚀**
