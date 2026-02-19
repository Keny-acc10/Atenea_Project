# ATENEA project

**Plataforma de aprendizaje para el examen de LETRAS de PRELIMA - Universidad de Lima**

Un MVP production-ready construido con Next.js 14, TypeScript y TailwindCSS, con diseño cyberpunk profesional y gamificación completa.

---

## 🚀 Características Principales

### Modos de Estudio
- **Teoría**: Contenido estructurado por 8 semanas y temas
- **Práctica**: 10 misiones por semana con sistema de progresión
- **Contrarreloj**: Prueba tu velocidad (MVP básico)
- **Modo Examen**: Simulación de examen real (MVP básico)

### Gamificación
- **Sistema de XP y Niveles**: E → D → C → B → A → S
- **5 Atributos**: Velocidad, Precisión, RV, Comprensión Lectora, PC
- **Radar Chart**: Visualización de progreso
- **Misiones**: 10 por semana con dificultad progresiva (Normal, Difícil, Elite)

### Diseño UI/UX
- Estilo **cyberpunk profesional** con HUD cards, glow effects, grid patterns
- Animaciones sutiles: typewriter, glitch, scanlines
- Responsive: desktop y mobile
- Accesibilidad: tipografía legible (Inter), buen contraste

### Tecnología
- **Frontend**: Next.js 14 (App Router), React 18, TypeScript
- **Styling**: TailwindCSS con configuración custom
- **Animaciones**: Framer Motion + CSS animations
- **Storage**: localStorage (sin backend)
- **Deploy**: Optimizado para Vercel

---

## 📦 Instalación

### Requisitos Previos
- Node.js 18+ 
- npm o yarn

### Pasos

1. **Clonar o descargar el repositorio**

```bash
cd Atenea_project
```

2. **Instalar dependencias**

```bash
npm install
```

3. **Ejecutar en desarrollo**

```bash
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

4. **Build de producción**

```bash
npm run build
npm start
```

---

## 🚢 Deploy en Vercel

### Opción 1: Deploy desde GitHub

1. Sube el código a un repositorio de GitHub
2. Ve a [vercel.com](https://vercel.com) e inicia sesión
3. Click en **"Add New Project"**
4. Selecciona tu repositorio
5. Vercel detectará automáticamente Next.js
6. Click en **"Deploy"**

### Opción 2: Deploy desde CLI

1. Instala Vercel CLI:

```bash
npm install -g vercel
```

2. Ejecuta en la raíz del proyecto:

```bash
vercel
```

3. Sigue las instrucciones (login, configuración)
4. Para producción:

```bash
vercel --prod
```

### Variables de Entorno

Este proyecto **no requiere** variables de entorno. Todo funciona con localStorage en el cliente.

---

## 📁 Estructura del Proyecto

```
Atenea_project/
├── app/                          # Next.js App Router
│   ├── globals.css              # Estilos globales + animaciones
│   ├── layout.tsx               # Layout principal
│   ├── page.tsx                 # Landing page (intro animada)
│   ├── home/                    # Dashboard principal
│   └── modes/                   # Modos de juego
│       ├── theory/              # Modo Teoría
│       │   └── [weekId]/[topicId]/
│       ├── practice/            # Modo Práctica
│       │   └── [weekId]/
│       │       └── mission/[missionId]/
│       │           └── result/
│       ├── timetrial/           # Contrarreloj (MVP)
│       └── exam/                # Examen (MVP)
├── components/                  # Componentes UI reutilizables
│   ├── HUDCard.tsx             # Tarjeta con estilo HUD
│   ├── HUDButton.tsx           # Botón cyberpunk
│   ├── ProgressBar.tsx         # Barra de progreso
│   ├── RadarChart.tsx          # Gráfico pentagonal (atributos)
│   ├── Typewriter.tsx          # Efecto máquina de escribir
│   └── CyberpunkBackground.tsx  # Fondo con grid/scanlines
├── lib/                         # Lógica de negocio
│   ├── types.ts                # Definiciones TypeScript
│   ├── curriculum.ts           # Semanas y temas
│   ├── questions.ts            # Pool de preguntas (seed data)
│   ├── storage.ts              # LocalStorage helpers
│   └── engine.ts               # Motor de scoring y misiones
├── public/                      # Archivos estáticos
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.js
└── README.md
```

---

## 🎮 Uso / Flujo de Usuario

1. **Landing Page (`/`)**
   - Animación de introducción: "Atenea project"
   - Efecto typewriter: "¿Preparado para ingresar a la Ulima?"
   - Botones "Sí" (ir a Home) / "No" (mensaje de espera)

2. **Home Dashboard (`/home`)**
   - Panel izquierdo: selección de modos
   - Panel derecho: stats (nivel, XP, atributos radar)

3. **Modo Teoría (`/modes/theory`)**
   - Grid de 8 semanas
   - Cada semana: 2 temas
   - Click en tema → ver contenido teórico (markdown formateado)

4. **Modo Práctica (`/modes/practice`)**
   - Seleccionar semana
   - Ver línea de 10 misiones (quest line)
   - Iniciar misión → responder preguntas
   - Al finalizar → ver resultados, XP ganado, atributos

5. **Modo Contrarreloj / Examen**
   - MVP básico: redirige a práctica o muestra placeholder

---

## 🎯 Curriculum y Contenido

### Semanas

- **S1**: Verbo principal y subordinado | Oración, frase y proposición
- **S2**: Conectores lógicos | Práctica de conectores
- **S3**: IDEA PRINCIPAL e IDEAS SECUNDARIAS | TEMA Y SUBTEMA *(Comprensión Lectora)*
- **S4**: Comas 1 | Comas 2
- **S5**: Comas 3 | Nivel inferencial
- **S6**: Concordancia verbal | Concordancia nominal
- **S7**: Adverbio | Gerundio, punto y coma
- **S8**: Dos puntos | Dos puntos en textos formales

### Preguntas

- **S1-S3**: 4 preguntas por misión
- **S4-S8**: 5 preguntas por misión
- Pool de ~30 preguntas reales en S1-S3, placeholders en S4-S8 (expandir en futuras versiones)

### Misiones

- **1-3**: Normal (⭐)
- **4-8**: Difícil (⭐⭐)
- **9-10**: Elite (⭐⭐⭐)

---

## 🏆 Sistema de Gamificación

### Niveles y XP

| Nivel | XP Requerido |
|-------|-------------|
| **E** | 0           |
| **D** | 200         |
| **C** | 500         |
| **B** | 900         |
| **A** | 1400        |
| **S** | 2000        |

### Atributos (0-100)

- **Velocidad**: Aumenta por rapidez al responder (comparado con tiempo target de 12s/pregunta)
- **Precisión**: % de aciertos
- **RV**: Sube con preguntas normales (sin lectura larga)
- **Comprensión Lectora**: Sube con preguntas de Semana 3 (textos largos)
- **PC** (Puntos de Confianza): Sube con cualquier pregunta desarrollada

### Cálculo de XP

```
XP Base = 15 por pregunta correcta
Multiplicador de Dificultad:
  - Normal: 1.0x
  - Difícil: 1.3x
  - Elite: 1.6x
Bonus de Velocidad: hasta +20% si respondes más rápido que el target
Bonus de Racha: +30% si precisión > 80%
```

---

## 🛠 Tecnologías y Dependencias

### Core
- **Next.js**: 14.1.0
- **React**: 18.2.0
- **TypeScript**: 5.3.3

### Styling
- **TailwindCSS**: 3.4.1
- **PostCSS**: 8.4.33
- **Autoprefixer**: 10.4.17

### Animaciones
- **Framer Motion**: 11.0.0

### Fonts
- **Google Fonts**: Inter (via Next.js font optimization)

### DevTools
- **ESLint**: 8.56.0
- **eslint-config-next**: 14.1.0

---

## 🧪 QA Manual - Checklist

Antes de considerar el MVP completo, verifica:

### Navegación
- [ ] Landing → click "Sí" → redirige a `/home`
- [ ] Landing → click "No" → muestra mensaje, botón "Volver a elegir"
- [ ] Home → click en cada modo (Teoría, Práctica, Contrarreloj, Examen) → navega correctamente
- [ ] Botones "Volver" funcionan en todas las páginas

### Modo Teoría
- [ ] Ver todas las 8 semanas
- [ ] Click en un tema → muestra contenido teórico
- [ ] Markdown se renderiza correctamente (títulos, negritas, listas)
- [ ] Botón "Ir a Práctica" navega a la semana correspondiente

### Modo Práctica
- [ ] Seleccionar semana → ver 10 misiones
- [ ] Misiones muestran estado (completada vs no completada)
- [ ] Iniciar misión → ver preguntas con opciones A-E
- [ ] Seleccionar respuesta → se marca visualmente
- [ ] Confirmar respuesta → avanza a siguiente pregunta
- [ ] Finalizar misión → ver pantalla de resultados
- [ ] Resultados muestran: correctas/total, %, XP ganado
- [ ] Resultados muestran atributos ganados
- [ ] Revisión muestra todas las preguntas con respuestas correctas/incorrectas
- [ ] Explicaciones se muestran para respuestas incorrectas

### Stats y Progreso
- [ ] Home muestra nivel actual (E-S)
- [ ] Barra de XP refleja progreso hacia siguiente nivel
- [ ] Radar chart muestra 5 atributos con valores
- [ ] Completar misión → XP aumenta
- [ ] Completar misión → atributos aumentan
- [ ] Recargar página → progreso se mantiene (localStorage)

### UI/UX
- [ ] Fondo cyberpunk visible (grid, scanlines)
- [ ] Animaciones funcionan (typewriter en landing, glitch)
- [ ] Botones tienen hover effects
- [ ] Cards tienen glow sutil
- [ ] Colores cyberpunk consistentes (azul, verde, rosa, morado, amarillo)
- [ ] Responsive en mobile (probar en 375px width)

### Edge Cases
- [ ] Navegar a ruta inexistente (ej: `/modes/theory/S99`) → muestra error/redirect
- [ ] Sin progreso guardado → inicia con valores default (Keny, nivel E, 0 XP)
- [ ] Completar misión varias veces → se puede reintentar

---

## 🔧 Personalización

### Cambiar nombre de usuario

Edita `lib/storage.ts`:

```typescript
export const DEFAULT_PROGRESS: PlayerProgress = {
  userName: 'TuNombre', // Cambia aquí
  // ...
};
```

### Ajustar umbrales de nivel

Edita `lib/types.ts`:

```typescript
export const LEVEL_THRESHOLDS: Record<Level, number> = {
  E: 0,
  D: 300,  // Cambia valores
  C: 700,
  // ...
};
```

### Añadir más preguntas

Edita `lib/questions.ts`, agrega objetos `Question` al array de cada semana.

### Cambiar colores

Edita `tailwind.config.ts`:

```typescript
colors: {
  cyber: {
    blue: '#00d9ff',    // Cambia colores
    purple: '#a855f7',
    // ...
  },
}
```

---

## 📝 Próximos Pasos (Post-MVP)

### Funcionalidades
- [ ] Completar preguntas para S4-S8 (actualmente placeholders)
- [ ] Implementación completa de Modo Contrarreloj (timer global, bonus)
- [ ] Implementación completa de Modo Examen (mezclar semanas, timer estricto)
- [ ] Historial detallado de partidas
- [ ] Estadísticas avanzadas (gráficos de progreso en el tiempo)
- [ ] Achievements/logros
- [ ] Modo oscuro / light mode toggle

### Técnico
- [ ] Migrar a base de datos (Supabase/Firebase) para persistencia cloud
- [ ] Autenticación de usuarios
- [ ] Backend para administrar preguntas dinámicamente
- [ ] Sistema de ranking/leaderboard
- [ ] PWA (Progressive Web App)
- [ ] Tests automatizados (Jest, React Testing Library)

### Contenido
- [ ] Expandir teoría con ejemplos interactivos
- [ ] Videos explicativos
- [ ] Flashcards para repaso rápido
- [ ] Simulacros oficiales completos

---

## 🐛 Troubleshooting

### Error: "Module not found"
```bash
rm -rf node_modules package-lock.json
npm install
```

### Estilos de Tailwind no se aplican
```bash
npm run dev
# Verifica que tailwind.config.ts incluya todas las rutas en `content`
```

### LocalStorage no persiste
- Verifica que estés en el mismo dominio/puerto
- Revisa la consola del navegador por errores
- Prueba en modo incógnito (puede haber límites de storage)

### Animaciones no funcionan
- Verifica que `framer-motion` esté instalado: `npm install framer-motion`
- Asegúrate que el componente es `'use client'`

---

## 📄 Licencia

Este proyecto es un MVP educativo. Libre de usar con atribución.

---

## 👤 Créditos

Desarrollado como parte del **ATENEA project** para estudiantes de PRELIMA - Universidad de Lima.

**Stack**: Next.js 14 • TypeScript • TailwindCSS • Framer Motion

---

## 📞 Soporte

Para preguntas, sugerencias o reportar bugs:
- Abre un issue en el repositorio
- O contacta al desarrollador

---

**¡Buena suerte en tu preparación para la Ulima!** 🎓✨
