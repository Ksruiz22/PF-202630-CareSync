# Informe técnico: la app móvil de CareSync

**Proyecto Final — CareSync Agentic Network (Universidad del Norte)**
Fecha: 2 de diciembre de 2026 · Código: [`caresync/movil/`](../movil/)

Este informe explica cómo está hecha la app móvil del paciente: qué tecnología usa,
cómo está arquitectada, cómo se conecta con el resto de CareSync y cómo está
organizado su código. Describe lo que está en `main`.

---

## 1. Qué es y para qué sirve

La app móvil es la cara del **Agente de Seguimiento** para el paciente. Una vez que el
profesional escribe el plan de tratamiento (en la PWA), la persona usa la app para:

- **Ver qué le toca hoy**, como un horario de clases: cada toma o tarea a su hora, con una
  marca de «Ahora».
- **Responder si cumplió** cada indicación con un toque («Lo hice» / «No pude»).
- **Leer su plan completo** con las palabras del profesional, empezando por las señales de
  alarma.
- **Recibir recordatorios** en el teléfono (notificaciones locales) de tomas y citas.
- **Hablar con el asistente** (el orquestador de agentes) para contar cómo se siente,
  resolver dudas o cambiar una cita.

El público son estudiantes de Uninorte atendidos en el CMU o el CAE, que miran el
teléfono entre clases. Por eso la pantalla principal responde en segundos dos preguntas:
**qué me toca ahora y qué sigue**.

Lo que la app **no** hace a propósito: registrar cuentas, hacer el triaje o editar el
plan. Eso sigue en la PWA; un caso abierto allí aparece aquí automáticamente.

---

## 2. Tecnología

| Capa | Tecnología | Versión | Para qué |
|---|---|---|---|
| Framework | **React Native** | 0.76.9 | Interfaz nativa en Android e iOS con un solo código |
| Plataforma | **Expo** (SDK 52) | ~52.0.0 | Compilación, módulos nativos, Expo Go para probar en el teléfono |
| Lenguaje | **TypeScript** | ~5.3 | Tipado estático (`npm run typecheck`) |
| UI | React 18.3.1 | 18.3.1 | Componentes funcionales y hooks |
| Web | `react-native-web` + Metro | ~0.19 | La misma app corre en el navegador |
| Datos y auth | **`roble-client`** | 3.0.0 | SDK de ROBLE (OpenLab Uninorte): login, tokens, CRUD de tablas |
| Credenciales | `expo-secure-store` | ~14.0 | Guarda los tokens en el llavero del sistema |
| Recordatorios | `expo-notifications` | ~0.29 | Notificaciones locales programadas |
| IDs | `expo-crypto` | ~14.0 | Genera los `_id` (UUID) de las filas que crea la app |
| Tipografía | Atkinson Hyperlegible (`@expo-google-fonts`) | 0.4 | Letra diseñada para legibilidad (I/l/1, O/0) |
| Iconos | `@expo/vector-icons` (Ionicons) | ~14.0 | Iconos de las pestañas y estados |
| Bordes seguros | `react-native-safe-area-context` | 4.12 | Respeta la barra de estado y la de gestos en Android e iOS |
| Pruebas | `tsx` | ^4.19 | Ejecuta las pruebas de la agenda sin red (`npm run prueba`) |

Identificadores de la app: `co.edu.uninorte.caresync` (Android e iOS), esquema
`caresync://`, orientación vertical y tema claro/oscuro automático (`app.json`).

### Servicios externos que consume

| Servicio | Cómo | Qué |
|---|---|---|
| **ROBLE** (`roble-api.openlab.uninorte.edu.co`) | `roble-client` con el contrato del proyecto | Autenticación y las tablas `casos`, `planes`, `indicaciones`, `adherencia`, `evoluciones`, `citas`, `recordatorios`, `conversaciones`, `eventos` |
| **API de CareSync en AWS** (API Gateway HTTP) | `fetch` a `POST /agente` con el token de ROBLE | El orquestador de agentes (triaje, agenda, seguimiento) |

La configuración se inyecta con variables `EXPO_PUBLIC_*` (`entorno.ejemplo`):
`EXPO_PUBLIC_ROBLE_BASE_URL`, `EXPO_PUBLIC_ROBLE_CONTRACT_ID`, `EXPO_PUBLIC_API_URL` y
`EXPO_PUBLIC_DEMO`. Son direcciones públicas, no secretos.

---

## 3. Arquitectura

### 3.1 Vista general

```mermaid
flowchart LR
  subgraph Telefono["Teléfono / navegador"]
    UI["Pantallas<br/>Hoy · Mi plan · Avisos · Asistente"]
    Logica["Lógica pura<br/>agenda.ts · avisos.ts"]
    F{{"Interfaz Fuente"}}
    FR["fuenteRoble"]
    FD["fuenteDemo<br/>(datos en memoria)"]
    SS[("Llavero<br/>SecureStore")]
    N["Notificaciones locales"]
  end
  subgraph Uninorte["OpenLab Uninorte"]
    R[("ROBLE<br/>auth + tablas")]
  end
  subgraph AWS["AWS"]
    API["API Gateway<br/>POST /agente"]
    O["Orquestador de agentes<br/>triaje · agenda · seguimiento"]
    L["Lambda de recordatorios"]
  end
  PWA["PWA<br/>(paciente y profesional)"]

  UI --> Logica
  UI --> F
  F --> FR
  F --> FD
  FR -->|login, lecturas,<br/>adherencia| R
  FR -->|token| SS
  FR -->|mensaje + caso| API --> O --> R
  Logica --> N
  L --> R
  PWA --> R
```

La app es un **cliente delgado sin backend propio**: lee y escribe en ROBLE con el SDK, y
para todo lo que requiere criterio llama al orquestador en AWS. Toda la lógica de
negocio local (qué toca hoy, qué avisar) son funciones puras sin React ni red.

### 3.2 Decisiones de arquitectura

**1. La interfaz `Fuente` separa las pantallas del origen de datos.**
`src/fuente.ts` define lo que las pantallas le piden al mundo: `restaurar`, `entrar`,
`salir`, `tratamientos`, `reportar` y `hablar`. Hay dos implementaciones
intercambiables:

- `fuenteRoble` — la real: ROBLE para los datos y `POST /agente` para conversar.
- `fuenteDemo` — datos inventados en memoria, sin cuenta ni red; aparece con
  `EXPO_PUBLIC_DEMO=1`. Sirve para recorrer todos los tipos de indicación.

Así ninguna pantalla tiene `if (demo)`: reciben una `Fuente` y no saben cuál es.

**2. Quién escribe qué.** Es la decisión central del diseño (comentario de cabecera de
`fuenteRoble.ts`):

- **Reportar una toma va directo a `adherencia`**, con `origen: 'app'`. Un botón de «sí»
  no es ambiguo, así que no hace falta una vuelta del modelo de lenguaje cada ocho horas.
  Deja el mismo registro que la herramienta `registrar_adherencia` del agente, y si la
  toma no se cumplió anota además un evento `indicacion_no_cumplida` para la bitácora del
  profesional. También marca como `respondido` el recordatorio por correo de esa toma,
  para que no llegue después.
- **Cómo se siente va siempre por el agente.** Un «3 de 10» o una frase suelta pueden ser
  señal de alarma; quien la evalúa y llama a `escalar_urgencia` es el agente. Una
  escritura directa guardaría el número sin que nadie decidiera si escalar.
- **El plan nunca se edita desde la app**: sigue siendo del profesional.

**3. Releer después de escribir.** Tras cada escritura, la app vuelve a leer de ROBLE.
El agente escribe en la base, no en la app, y es la única forma de que la pantalla no
muestre algo desactualizado.

**4. La agenda se calcula en el teléfono.** `src/agenda.ts` convierte las indicaciones
del plan en las tomas del día, en lugar de leer la tabla `recordatorios`. Esa tabla la
llena una Lambda; si la app dependiera de ella, un plan recién escrito se vería vacío.
La regla es un **espejo exacto** de `caresync_comun/frecuencia.py` (la que usan los
correos) y de `app/src/frecuencia.ts` (la PWA), para que el mismo plan pregunte a la
misma hora en el teléfono y en el correo:

- Entiende frases como «cada 8 horas», «3 veces al día», «diario», «semanal».
- Usa las horas fijadas por el profesional (`indicaciones.horas`, p. ej. `06:00,18:00`)
  o, si no hay, la ventana de **8:00 a 19:00** hora de Bogotá (UTC−5 fijo, aunque el
  teléfono esté en otra zona).
- Intervalo mínimo de 4 horas.
- Clasifica cada indicación por su tipo de acompañamiento: `toma`, `hito`, `serie`,
  `vigilancia`, `reposo` o `abierta`.

**5. Notificaciones locales, no push.** `src/notificaciones.ts` programa en el propio
aparato los avisos de los próximos tres días (tope de 40, por debajo del límite de 64 de
iOS). Cada sincronización borra y reprograma todo, así una toma ya respondida o una
indicación desactivada deja de sonar. La pantalla de Avisos y el teléfono usan **la misma
lista** (`avisosDe` en `src/avisos.ts`), para que nunca se anuncie algo que la pantalla no
muestra. Un push real necesitaría una tabla `dispositivos` y que la Lambda envíe.

**6. Sesión segura y renovación de tokens.**

- En el teléfono los tokens van al **llavero del sistema** (`expo-secure-store`); en la web
  a `localStorage`, como la PWA. Metro elige `almacen.web.ts` automáticamente al compilar
  para navegador.
- ROBLE en producción **rota el token de renovación en cada uso** y revoca la sesión si
  recibe uno ya usado. La app reemplaza la renovación del SDK para guardar el token nuevo,
  y garantiza **una sola renovación a la vez** aunque lleguen dos 401 juntos.
- Antes de llamar a `/agente` (que no pasa por el SDK) y al restaurar la sesión, renueva
  el token si le quedan menos de dos minutos.
- La recuperación de contraseña sólo pide el correo; el cambio ocurre en la página de
  ROBLE y la app nunca ve ese token.

**7. Tolerancia a fallos parciales.** Cada tabla se lee por separado: si una falla, las
demás se muestran igual (que no haya plan no deja la pantalla en blanco). Los
`boolean`/`int4` de ROBLE pueden llegar como texto, así que los tipos de `src/tipos.ts`
son laxos y se normalizan con `esVerdad` e `idDe`.

**8. Los `_id` los genera la app** con `expo-crypto` (UUID), porque en ROBLE producción las
tablas no tienen el valor por defecto que los generaba, y Hermes (el motor de JS en el
teléfono) no trae `crypto.randomUUID`.

### 3.3 Flujo de una sesión

```mermaid
sequenceDiagram
  actor P as Paciente
  participant App
  participant SS as Llavero
  participant R as ROBLE
  participant A as POST /agente

  App->>SS: restaurar tokens
  App->>R: renovar si vence · currentUser
  App->>R: leer casos vigentes y, por caso,<br/>plan, indicaciones, adherencia, citas...
  App->>App: agenda del día + avisos (3 días)
  App->>App: programar notificaciones locales
  P->>App: «Lo hice» en una toma
  App->>R: create adherencia (origen: app)
  App->>R: update recordatorios → respondido
  App->>R: releer
  P->>App: «Hoy me siento 3/10, me duele...»
  App->>A: { mensaje, caso_id, agente? }
  A->>R: el agente evalúa y escribe (o escala)
  App->>R: releer conversación y estado
```

A qué agente va un mensaje lo decide `agenteParaMensaje`: casi siempre ninguno, y el
orquestador elige según el estado del caso (seguimiento si hay plan, agenda si se está
agendando). El botón «Agendar» abre la conversación con `agente: 'agenda'`.

---

## 4. Estructura del código

```
caresync/movil/
├── App.tsx                 Raíz: arranque, acceso/sesión, pestañas y sincronización
├── index.ts                Registro del componente raíz para Expo
├── app.json                Configuración de Expo (nombre, paquete, plugins)
├── package.json            Dependencias y scripts
├── tsconfig.json           TypeScript estricto
├── entorno.ejemplo         Plantilla del .env (direcciones públicas)
├── README.md               Cómo correrla y qué falta
├── DESIGN.md               Sistema visual y su porqué
├── scripts/
│   └── copia_de_trabajo.sh Copia a WSL, instala y sirve en el puerto 5173
└── src/
    ├── tipos.ts            Filas de ROBLE y tipos de dominio (Tratamiento, Turno…)
    ├── fuente.ts           Interfaz Fuente (contrato pantallas ↔ datos)
    ├── fuenteRoble.ts      Implementación real: ROBLE + POST /agente + tokens
    ├── fuenteDemo.ts       Implementación de demostración en memoria
    ├── agenda.ts           Lógica pura: frecuencias, tomas del día, hitos, series
    ├── agenda.prueba.ts    Pruebas de la agenda (sin red)
    ├── avisos.ts           Lista única de avisos para pantalla y teléfono
    ├── notificaciones.ts   Notificaciones locales (nativo)
    ├── notificaciones.web.ts  Variante para navegador
    ├── almacen.ts          Tokens en SecureStore (nativo)
    ├── almacen.web.ts      Tokens en localStorage (web)
    ├── tema.ts             Colores claro/oscuro, tipografía, espaciado
    ├── piezas.tsx          Componentes base: Tarjeta, Seccion, Boton, Etiqueta…
    ├── movimiento.tsx      Animaciones (Aparece, Rebote) y «reducir movimiento»
    └── pantallas/
        ├── Acceso.tsx      Entrar y recuperar contraseña
        ├── Hoy.tsx         Resumen y horario del día con respuestas de un toque
        ├── MiPlan.tsx      El plan completo, ordenado por urgencia
        ├── Avisos.tsx      Avisos de los próximos días agrupados por día
        └── Asistente.tsx   Conversación con el orquestador de agentes
```

### 4.1 Capas

| Capa | Archivos | Regla |
|---|---|---|
| **Presentación** | `App.tsx`, `pantallas/*`, `piezas.tsx`, `movimiento.tsx`, `tema.ts` | Sólo React; reciben datos y callbacks, no saben de ROBLE |
| **Dominio** | `agenda.ts`, `avisos.ts`, `tipos.ts` | Funciones puras, sin React ni red: se prueban con `npm run prueba` |
| **Acceso a datos** | `fuente.ts`, `fuenteRoble.ts`, `fuenteDemo.ts` | Todo lo que sale del teléfono pasa por la interfaz `Fuente` |
| **Plataforma** | `almacen(.web).ts`, `notificaciones(.web).ts` | Una variante por plataforma; Metro elige por la extensión `.web.ts` |

### 4.2 Navegación

No usa una librería de navegación: `App.tsx` maneja tres fases (`arranque` → `acceso` →
`sesion`) y, dentro de la sesión, una barra inferior con cuatro pestañas (**Hoy**,
**Mi plan**, **Avisos**, **Asistente**) controlada por estado de React. Con cuatro
pestañas planas y sin pilas de pantallas, esto evita una dependencia.

### 4.3 Convenciones

- **Código y nombres en español**, coherente con el dominio (`tratamientos`, `reportar`,
  `porResponder`).
- **Comentarios que explican el porqué**, con la fecha y la causa de cada decisión
  (incidentes de tokens, ventanas horarias acordadas, etc.).
- La tipografía se elige con `fontFamily` (`F.regular` / `F.negrita`) y nunca con
  `fontWeight`, que con fuentes cargadas falla en Android y en la web.

---

## 5. Diseño visual (resumen de `DESIGN.md`)

- **El día como horario de clases**: horas en una columna, una línea que las une y la
  marca de «Ahora». Sólo lleva botones lo que ya se puede responder (desde una hora antes);
  cada toma dice su frecuencia y su posición («Cada 8 horas, la 2 de 3 de hoy»).
- **Color sobrio con un acento**: el verde azulado de la marca (el mismo de la PWA); coral
  sólo para lo que pide atención, verde para lo hecho, ámbar para lo que no se pudo y rojo
  sólo para emergencias y errores. Contraste de 4,5:1 en claro y oscuro.
- **Una sola familia tipográfica**, Atkinson Hyperlegible, para leer dosis y horas al sol.
- **Movimiento mínimo**: un *fade-through* al cambiar de pestaña y un pequeño rebote al
  registrar una respuesta. Respeta «reducir movimiento» del sistema.
- Franja de **aviso de emergencia** siempre disponible.

---

## 6. Calidad y pruebas

- `npm run typecheck` — TypeScript sin emitir.
- `npm run prueba` — pruebas de `agenda.ts` (`agenda.prueba.ts`, ~280 líneas): frecuencias,
  horas fijas, ventana de Bogotá, tomas del día, hitos y series, sin tocar red ni ROBLE.
- Modo demostración para revisar visualmente todos los tipos de indicación.

---

## 7. Ejecución y despliegue

- **Desarrollo:** el proyecto vive en OneDrive, así que no se instala ahí (`node_modules`
  se sincronizaría entero). `scripts/copia_de_trabajo.sh` copia la app a WSL
  (`~/_scratch/<fecha>/movil`), instala y la sirve en `http://localhost:5173`, el único
  puerto de desarrollo que el API admite por CORS.
- **Teléfono:** `npx expo start` en esa copia y abrir el QR con **Expo Go**. Las
  notificaciones programadas funcionan ahí.
- **Web publicada:** el export web de Expo se sirvió para la presentación del 24 de
  noviembre desde AWS (EC2 con nginx detrás de CloudFront, con HTTPS, que es obligatorio
  porque la generación de UUID en web exige contexto seguro).

---

## 8. Limitaciones conocidas y trabajo futuro

| Limitación | Consecuencia | Siguiente paso |
|---|---|---|
| La vista del profesional aún no guarda `tipo` ni las demás columnas de `indicaciones` | Toda indicación real se trata como `otro`: se pregunta por su frecuencia, sin controles, series ni vigilancias | Completar el formulario del profesional en la PWA |
| No hay push | Los avisos se renuevan sólo al abrir la app (cubren 3 días) | Tabla `dispositivos` y envío desde la Lambda |
| Las horas por defecto (8:00–19:00) son una convención | Falta validación clínica | Revisarlas con personal del CMU/CAE |
| El registro de cuentas está en la PWA | El primer ingreso exige pasar por la web | Pantalla de registro en la app |
| Integración con relojes (Health Connect) | En desarrollo en la rama `feat/reloj-health-connect`, aún no en `main` | Terminar y fusionar |

---

## 9. Conclusión

La app móvil es un cliente React Native/Expo, delgado y tipado, que reutiliza la
infraestructura existente de CareSync —ROBLE para datos y autenticación, el orquestador
en AWS para el criterio clínico— sin backend propio. Sus decisiones clave son separar las
pantallas del origen de datos con la interfaz `Fuente`, escribir directo sólo lo que no
es ambiguo (un «sí» o «no») y dejar al agente todo lo que puede ser una señal de alarma,
y calcular la agenda en el teléfono con la misma regla que los correos para que el
paciente reciba un mensaje coherente en todos los canales.
