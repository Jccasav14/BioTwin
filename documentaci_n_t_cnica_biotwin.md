# 1. Título

# 🧬 BioTwin: Plataforma Móvil de Gemelo Digital Clínico y Salud Preventiva

> **Repositorio Oficial:** [https://github.com/Jccasav14/BioTwin](https://github.com/Jccasav14/BioTwin)  
> **Stack Principal:** React Native (Obligatorio) · Arquitectura Domain-Driven Design (DDD)  
> **Enfoque:** Salud Preventiva · Gemelo Digital Interactivo · Simulación Predictiva

---

## 👥 Equipo de Desarrollo

| Integrante | Usuario GitHub | Correo Institucional / Personal |
| :--- | :--- | :--- |
| **Jose Saltos** | [`@Stoic-path`](https://github.com/Stoic-path) | `jasaltosv@uce.edu.ec` / `josekatana98@gmail.com` |
| **Jean Casa** | [`@Jccasav14`](https://github.com/Jccasav14) | `jeancasaxd60@gmail.com` |
| **Gabriel Toro** | [`@gaboToro`](https://github.com/gaboToro) | `egtoro@uce.edu.ec` / `gabrietoro@yahoo.com` |
| **Ramses Riofrio** | [`@RamCupido`](https://github.com/RamCupido) | `arriofrio@uce.edu.ec` |

---

# 2. Descripción

## 2.1. Problemática
Actualmente existe una desconexión crítica entre las consultas médicas hospitalarias y la vida diaria del paciente, lo que provoca el abandono temprano de tratamientos y la saturación de emergencias por enfermedades crónicas prevenibles (diabetes tipo 2, hipertensión y trastornos metabólicos):

* **Desde el paciente:** Sale del hospital o del nutricionista con exámenes de laboratorio en formatos técnicos (PDFs y tablas con valores como $HbA1c$, triglicéridos o creatinina) que no comprende. Al no percibir avances inmediatos, pierde motivación y abandona los hábitos recomendados en pocos días.
* **Desde el profesional de la salud:** Médicos y nutricionistas operan a ciegas durante el 99% del tiempo entre consultas. Toman decisiones con una "fotografía estática" tomada cada seis meses (peso, estatura y sangre del día de la cita), sin visibilidad real sobre cuánto camina, qué come o cómo duerme el paciente en casa.
* **Consecuencia:** El sistema de salud interviene de forma reactiva y tardía, únicamente cuando ocurre una descompensación aguda.

## 2.2. Posibles Complicaciones y Limitaciones
Para garantizar un desarrollo realista y defendible ante un jurado, identificamos las siguientes limitaciones técnicas y operativas:

1. **Interoperabilidad Hospitalaria (HL7 / FHIR):** Los hospitales y laboratorios en Ecuador manejan sistemas heterogéneos y cerrados; acceder a APIs clínicas reales en fase de prototipo es complejo.
2. **Privacidad y Seguridad de Datos Sensibles:** El historial clínico exige cifrado en tránsito y en reposo, además de cumplimiento normativo (LOPDP en Ecuador / estándares HIPAA).
3. **Consumo de Batería y Permisos de Sensores:** El monitoreo continuo con podómetro y acelerómetro en segundo plano puede drenar la batería o ser bloqueado por restricciones de Android/iOS.
4. **Precisión de Modelos Predictivos:** Una proyección médica errónea puede generar falsa seguridad o ansiedad; el simulador debe dejar claro que es una herramienta **educativa y preventiva**, no un diagnóstico médico definitivo.
5. **Adherencia Tecnológica:** Pacientes mayores o con baja alfabetización digital pueden abandonar la app si la interfaz está sobrecargada.

## 2.3. Solución Planteada
Desarrollamos **BioTwin**, un ecosistema móvil interactivo en **React Native** estructurado bajo **Domain-Driven Design (DDD)**, diseñado para integrarse con hospitales, laboratorios y consultorios nutricionales:

* **Ingesta sin fricción:** Recibe la información médica dura (exámenes de sangre, biometrías, diagnósticos y antropometría: peso, estatura, % de grasa, masa muscular) y la cruza automáticamente con el estilo de vida diario (alimentación, hidratación, sueño y actividad física capturada pasivamente con el podómetro y acelerómetro del celular).
* **Plano Corporal Interactivo (Gemelo Digital):** En lugar de tablas numéricas incomprensibles, traduce los datos en una visualización anatómica interactiva donde el paciente observa el estado de sus sistemas (**cardiovascular, metabólico, muscular y renal**) mediante un código de colores claro en tiempo real.
* **Simulador Predictivo ("¿Qué pasaría si...?"):** Permite al usuario proyectar cómo mejorarían sus biomarcadores en sangre y su peso en los próximos meses si aumenta sus pasos diarios o cumple su plan nutricional, transformando datos clínicos en una guía preventiva accionable.

---

# 3. Prototipado (Figma y Diseño UX/UI)

El diseño de la interfaz en Figma se rige estrictamente por la **Ley de Hick** (*a mayor número de opciones o estímulos, mayor es el tiempo de decisión y la carga cognitiva*). Por ello, **ninguna pantalla supera los 5 componentes principales**.

## 3.1. Identidad Visual y Línea Gráfica

* **Concepto del Logo:** Un isotipo minimalista que fusiona una silueta humana geométrica estilizada con una doble hélice de ADN/pulso cardíaco en el centro, simbolizando el vínculo entre el cuerpo físico y su reflejo digital.
* **Estilo Visual:** *Clean Clinical Modernism* (estética médica limpia, tarjetas con bordes redondeados `16px`, sombras suaves, alto contraste para accesibilidad).
* **Paleta de Colores:**
  * **Primario (Confianza Clínica):** Azul Bio `#0F62FE`
  * **Fondo Principal:** Blanco Humo `#F8FAFC` (Modo Claro) / Azul Pizarra `#0F172A` (Modo Oscuro opcional)
  * **Semáforo del Gemelo Digital (Estados de Órganos):**
    * 🟢 Óptimo: `#10B981` (Verde Esmeralda)
    * 🟡 Precaución / Riesgo Moderado: `#F59E0B` (Ámbar)
    * 🔴 Alerta Preventiva: `#EF4444` (Rojo Coral)
  * **Texto Principal:** Gris Carbón `#1E293B`
* **Tipografía:**
  * **Títulos y Encabezados:** `Plus Jakarta Sans` (SemiBold / Bold) — Moderna, geométrica y legible.
  * **Cuerpo y Datos Clínicos:** `Inter` (Regular / Medium) — Optimizada para pantallas móviles y números tabulares (`tabular-nums`).

## 3.2. Estructura de Pantallas (Máximo 5 Componentes por Pantalla)

### Pantalla 1: Home — Gemelo Digital Interactivo (`DigitalTwinScreen`)
*Objetivo: Que el usuario entienda el estado de su salud en menos de 3 segundos.*

```text
+-----------------------------------+
| [1] Header: Saludo + Estado Global|
+-----------------------------------+
|                                   |
|     [2] Plano Corporal SVG        |
|    (Órganos interactivos con      |
|     código de color en vivo)      |
|                                   |
+-----------------------------------+
| [3] Tarjeta de Órgano Seleccionado|
|  (Ej: Metabólico - HbA1c: 6.1%)   |
+-----------------------------------+
| [4] Barra de Sensores Hoy         |
|  (Pasos: 6,420 | Sueño: 7.2h)     |
+-----------------------------------+
| [5] Bottom Navigation Bar         |
+-----------------------------------+
```
* **Componentes (5/5):**
  1. `HeaderStatus`: Nombre del paciente + badge de estado general.
  2. `InteractiveBodyCanvas`: Plano corporal SVG con 4 zonas táctiles (Cardiovascular, Metabólico, Muscular, Renal).
  3. `OrganSummaryCard`: Resumen simple en lenguaje humano del órgano tocado.
  4. `PassiveSensorStrip`: Lectura en tiempo real del podómetro/acelerómetro.
  5. `BottomTabBar`: Navegación minimalista (3 iconos: Gemelo, Simulador, Perfil Clínico).

---

### Pantalla 2: Simulador Predictivo (`PredictiveSimulatorScreen`)
*Objetivo: Motivar al paciente mostrando el impacto futuro de sus hábitos.*

```text
+-----------------------------------+
| [1] Selector de Horizonte         |
|     [ 1 Mes ] [ 3 Meses ] [ 6M ]  |
+-----------------------------------+
| [2] Gráfica de Proyección Dual    |
|  (Tendencia Actual vs Simulada)   |
+-----------------------------------+
| [3] Slider: Pasos Diarios         |
|     |-------●-------| 8,500/día   |
+-----------------------------------+
| [4] Slider: Cumplimiento Dieta    |
|     |----------●----| 85%         |
+-----------------------------------+
| [5] Tarjeta de Impacto Estimado   |
|  "Tu HbA1c bajaría ~0.6% en 3M"   |
+-----------------------------------+
```
* **Componentes (5/5):**
  1. `TimeHorizonSegmentedControl`: Selector de 1, 3 o 6 meses.
  2. `ProjectionChart`: Curva comparativa (línea actual vs. línea proyectada).
  3. `StepsHabitSlider`: Control deslizante interactivo de actividad física.
  4. `NutritionAdherenceSlider`: Control deslizante de apego al plan nutricional.
  5. `ImpactFeedbackBanner`: Traducción del resultado a lenguaje motivacional claro.

---

### Pantalla 3: Perfil Clínico e Ingesta (`ClinicalProfileScreen`)
*Objetivo: Centralizar exámenes médicos y antropometría sin abrumar al usuario.*

```text
+-----------------------------------+
| [1] Tarjeta Antropométrica        |
|  Peso | Estatura | %Grasa | IMC   |
+-----------------------------------+
| [2] Botón de Ingesta Rápida       |
|  [ + Sincronizar Examen / PDF ]   |
+-----------------------------------+
| [3] Lista de Biomarcadores Clave  |
|  • Glucosa / HbA1c      [Ámbar]   |
|  • Triglicéridos        [Verde]   |
|  • Creatinina           [Verde]   |
+-----------------------------------+
| [4] Estado de Sincronización      |
|  (Última cita: Hospital / Nutri)  |
+-----------------------------------+
| [5] Bottom Navigation Bar         |
+-----------------------------------+
```
* **Componentes (5/5):**
  1. `AnthropometryCard`: Resumen visual de composición corporal.
  2. `LabUploadAction`: Botón único para importar resultados (JSON/FHIR o escaneo de PDF).
  3. `BiomarkerList`: Lista simplificada con semáforo de colores (sin tablas densas).
  4. `ClinicSyncBadge`: Indicador de conexión con el médico/nutricionista.
  5. `BottomTabBar`: Navegación persistente.

---

# 4. Metodología, Arquitectura Frontend y Flujo de Trabajo

## 4.1. Metodología de Desarrollo
* **Marco de Trabajo:** **Scrum ligero** (sprints cortos de 1 semana con entregas incrementales).
* **Arquitectura de Software:** **Domain-Driven Design (DDD)** aplicado al Frontend en React Native, separando estrictamente la lógica de negocio clínica de la interfaz gráfica y de los sensores del dispositivo.

## 4.2. Stack Tecnológico (React Native Obligatorio)
* **Framework Móvil:** React Native (Expo Managed Workflow o Bare Workflow con TypeScript).
* **Navegación:** React Navigation (Bottom Tabs + Native Stack).
* **Gestión de Estado:** Zustand (ligero y compatible con arquitectura modular DDD).
* **Sensores Nativos:** `expo-sensors` (Pedometer y Accelerometer) / `react-native-sensors`.
* **Gráficos y Plano Corporal:** `react-native-svg` (para el Gemelo Digital interactivo) + `victory-native` o `react-native-gifted-charts` (para el simulador).
* **Estilos:** NativeWind (Tailwind CSS para React Native) o `StyleSheet` tipado.

## 4.3. Estructura de Carpetas bajo DDD
```text
src/
├── domain/                  # Reglas de negocio puras (independiente de React)
│   ├── digital-twin/        # Entidades: OrganSystem, HealthStatus, Biomarker
│   ├── simulator/           # Motor de cálculo predictivo (casos de uso)
│   └── patient/             # Entidad Patient y medidas antropométricas
├── application/             # Casos de uso y orquestación (Hooks / Stores)
│   ├── useDigitalTwin.ts
│   └── useHabitSimulation.ts
├── infrastructure/          # Adaptadores externos
│   ├── sensors/             # Implementación de Podómetro y Acelerómetro
│   ├── clinical-api/        # Cliente REST / Mock FHIR para exámenes médicos
│   └── storage/             # Persistencia local cifrada (MMKV / SecureStore)
└── presentation/            # Capa UI (React Native)
    ├── components/          # Componentes reutilizables (máx. 5 por pantalla)
    ├── screens/             # DigitalTwinScreen, PredictiveSimulatorScreen, ClinicalProfileScreen
    └── theme/               # Colores, tipografía y espaciados (Figma tokens)
```

## 4.4. Estrategia de Ramas (Git Workflow)
El repositorio sigue estrictamente un flujo de **3 ramas permanentes en orden jerárquico** más ramas temporales de funcionalidad:

```text
feature/*  ──▶  dev  ──▶  qa  ──▶  main
```

* `main`: Código estable y listo para producción / presentación final.
* `qa`: Entorno de pruebas integrales, validación de sensores y revisión UX/UI.
* `dev`: Rama de integración continua donde convergen todas las funcionalidades.
* `feature/<nombre>`: Ramas creadas desde `dev` para cada tarea (ejemplo: `feature/docs-readme`, `feature/digital-twin-svg`, `feature/pedometer-sensor`).

**Ejemplo para subir esta documentación:**
```bash
git checkout dev
git pull origin dev
git checkout -b feature/docs-arquitectura
# Agregar el archivo README_BIOTWIN.md
git add README_BIOTWIN.md
git commit -m "docs: agregar documentación técnica completa de BioTwin"
git push -u origin feature/docs-arquitectura
# Luego abrir Pull Request hacia -> dev
```

---

# 5. Evaluación Honesta: ¿Este proyecto permite ganar la competición?

### Respuesta Directa y Honesta: **SÍ tiene potencial de primer lugar, PERO solo si evitas el error típico de los proyectos universitarios.**

#### ✅ Por qué SÍ puedes ganar:
1. **Resuelve un dolor real y masivo:** La mayoría de proyectos estudiantiles hacen apps genéricas de "registro de calorías" o "recordatorio de pastillas". Un **Gemelo Digital Clínico** con enfoque preventivo y arquitectura **DDD** suena y se siente a nivel de *startup HealthTech* real.
2. **Impacto visual inmediato:** En una competencia, el jurado decide en los primeros 2 minutos. Ver un cuerpo humano interactivo que cambia de color según exámenes médicos reales es infinitamente más memorable que un CRUD con tablas.
3. **Uso real de hardware:** Integrar el podómetro/acelerómetro nativo demuestra dominio real de React Native, no solo pantallas estáticas.

#### ⚠️ El riesgo que te haría perder:
Si el día de la presentación muestras un prototipo donde el usuario igual tiene que llenar datos a mano, o si el "simulador predictivo" parece una gráfica falsa desconectada de la realidad, el jurado lo verá como "una maqueta bonita más".

---

## 🚀 El Factor "Rompe-Esquemas" (Killer Feature para Ganar)

Para asegurar la victoria y dejar atrás a los demás equipos, implementen **una (o ambas) de estas funcionalidades en vivo durante la demo**:

### 1. Escaneo Instantáneo de Examen de Sangre Real (OCR / IA) en Vivo
* **Qué hace:** En la presentación, tomas una foto con el celular a un **examen de sangre impreso real** (o subes un PDF de laboratorio). En 3 segundos, la app extrae automáticamente `Glucosa`, `HbA1c`, `Triglicéridos` y `Creatinina`, y **en tiempo real el Gemelo Digital se ilumina** (por ejemplo, el sistema metabólico pasa de verde a ámbar).
* **Por qué rompe esquemas:** Elimina por completo la objeción de *"¿y cómo van a conectarse con los hospitales?"*. Demuestra que BioTwin funciona **hoy mismo** con cualquier laboratorio del país sin esperar convenios burocráticos.

### 2. "Modo Viaje en el Tiempo" en Vivo con el Acelerómetro
* **Qué hace:** En la pantalla del Gemelo Digital, colocan un botón de **"Simular 30 días de sedentarismo vs. 30 días activos"** que se alimenta de los pasos que das *en ese mismo instante frente al jurado*. Al caminar 10 pasos con el celular en la mano, el jurado ve cómo el sensor nativo responde en vivo y proyecta la mejora cardiovascular en el Gemelo Digital.
* **Por qué rompe esquemas:** Convierte una exposición aburrida de diapositivas en una **demostración física interactiva** imposible de olvidar para los jueces.