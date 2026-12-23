# Hello World – Demo de Contenedorización con Python (Desarrollo Impulsado por Especificaciones)

## Contexto
- Espacio de trabajo: Repositorio de demostración Bob SDD. Utiliza el modo **🧭 Spec-Driven Development (`sdd`)**.
- Sigue las habilidades (*skills*) de SDD en `.bob/skills/`:
  - `sdd-sdlc-discovery-gap-analysis`
  - `sdd-requirements-management`
  - `sdd-requirements-traceability`
  - `sdd-mermaid-diagram-readability` (para cualquier diagrama Mermaid)
  - `sdd-twelve-factor-compliance` (verificación final)
- **No** hagas preguntas de aclaración. Registra cualquier punto abierto como un **supuesto** (*assumption*) explícito en las especificaciones.
- Nombre de la máquina anfitriona (*host*): **`User Desktop`**. Usa exactamente esta ortografía en todas partes.

## Objetivo
Construir una **Demo de Contenedorización de Hello World en Python** para la máquina local **User Desktop**. Es una aplicación web moderna de una sola página (*single-page app*) que se ejecuta de forma nativa y en Docker con un comportamiento idéntico.

## Flujo de trabajo (ejecutar en este orden, la especificación primero)
1. **Especificar** $\rightarrow$ `helloworldapp/specs/`
   - Crear: `plan.md`, `implementation.md`, `testing.md`, `quickstart.md`.
   - Asignar identificadores únicos: funcionales `REQ-001…`, no funcionales `NFR-001…`, especificaciones `SPEC-001…`.
   - Cada requisito necesita criterios de aceptación medibles.
   - Crear `helloworldapp/specs/README.md` como índice. Debe tener una tabla con las columnas `SPEC-ID | Título | Cubre (REQ/NFR) | Enlace`, y cada `SPEC-ID` debe enlazar a su sección mediante un enlace relativo, por ejemplo: `[SPEC-001](implementation.md#spec-001)`.
   - Crear `helloworldapp/specs/traceability.md`, una matriz: `REQ/NFR → SPEC → archivo de código → prueba`.
   - Opcionalmente, añadir un diagrama Mermaid (de arquitectura o flujo), legible y con pocos nodos.
2. **Implementar** $\rightarrow$ `helloworldapp/code/` (siguiendo las especificaciones)
3. **Probar** $\rightarrow$ `helloworldapp/tests/`
4. **Automatizar** $\rightarrow$ `helloworldapp/automations/` (scripts para ejecutar de forma nativa, ejecutar con Docker Compose y ejecutar pruebas)
5. **Verificar**: ejecutar las pruebas y la revisión de los 12 factores (*12-factor*), y corregir los hallazgos. Luego actualizar la matriz de trazabilidad con los archivos y resultados reales.

## Requisitos Funcionales

### 1. Interfaz de Usuario (UI)
- Aplicación de una sola página en **HTML / CSS / JavaScript puro (Vanilla)**, servida por Python.
- Tema oscuro, estilo *glassmorphism*:
  - paneles semitransparentes con `backdrop-filter: blur()`
  - `border-radius ≥ 12px`, sombras suaves, colores de acento cohesivos
  - responsiva, contenido centrado en escritorio y móvil
- Elementos:
  - Encabezado de título: **"Hello World – Python Containerization Demo"**
  - Campo de texto (`<input type="text">`) para un mensaje personalizado, ej. *"User Desktop is awesome"*
  - Botón prominente **"Generate Greeting"** con animación al pasar el cursor (*hover*) y al presionar
  - Área de salida (`<pre>` o `<textarea readonly>`) en una **fuente monoespaciada**
  - Pie de página / barra de estado que muestre el entorno:
    - nativo $\rightarrow$ `User Desktop – Local`
    - Docker $\rightarrow$ el nombre de host del contenedor (*container hostname*)

### 2. Lógica de Conversión de Mensajes
- En cada clic de **Generate Greeting**, llamar a una función pequeña y comprobable `generateGreeting(msg)`.
- La entrada `"User Desktop is awesome"` produce exactamente:
  `Hello World! ✦ User Desktop is awesome ✦ Powered by Python on User Desktop`
- Una entrada vacía o solo con espacios en blanco produce exactamente: `Hello World!`
- La salida debe contener siempre la cadena literal `Hello World`.

### 3. Contenedorización
- `Dockerfile`:
  - **multietapa** (*multi-stage*), imagen final mínima
  - solo las dependencias necesarias para servir la aplicación (por ejemplo, `http.server` de Python o Flask)
  - expone el puerto **8080**
  - inicia el servidor en `0.0.0.0`
- `docker-compose.yml`:
  - mapea `8080:8080`
  - `restart: unless-stopped`
  - `container_name: user-desktop-helloworld`
- `.dockerignore`: excluye `.git/`, `node_modules/`, `__pycache__/`, `*.md`, pruebas y archivos similares.
- La aplicación debe ejecutarse de forma nativa (`python app.py`) y en Docker con un comportamiento idéntico.

## Restricciones No Funcionales / Técnicas
- Python **3.11+**.
- 100 % local: sin llamadas a API externas, sin CDN ni descargas de fuentes web.
- Configuración (puerto, host) mediante variables de entorno con valores predeterminados (*12-factor*).
- Tono limpio y profesional en todo el texto dentro de la aplicación.

## Estructura de Entregables
```text
helloworldapp/
├── README.md
├── specs/            # README.md (índice de SPEC), plan.md, implementation.md, testing.md, quickstart.md, traceability.md
├── code/             # app.py, static/ (HTML, CSS, JS), Dockerfile, docker-compose.yml, .dockerignore
├── tests/            # pruebas unitarias para generateGreeting + comportamiento del servidor/pie de página
└── automations/      # scripts run-native, run-docker, run-tests
```

`helloworldapp/README.md` debe cubrir:
- propósito del proyecto y cómo demuestra la contenedorización
- prerrequisitos (Docker Desktop o Docker Engine, Python 3.11+)
- instrucciones de ejecución paso a paso para los modos nativo y contenedorizado
- una mención de `User Desktop` como nombre de host

## Criterios de Aceptación
- [ ] `helloworldapp/specs/README.md` enumera cada `SPEC-ID` con un enlace relativo funcional.
- [ ] Cada `REQ/NFR` está trazado a una `SPEC`, un archivo de código y una prueba en `traceability.md`.
- [ ] `docker compose up` inicia la aplicación sin errores y la interfaz de usuario está disponible en `http://localhost:8080`.
- [ ] Cualquier mensaje personalizado produce una salida que contiene `Hello World`; una entrada vacía produce `Hello World!`.
- [ ] La interfaz de usuario muestra el estilo oscuro *glassmorphism* con elementos redondeados y el pie de página muestra el texto de entorno correcto.
- [ ] El nombre del contenedor es `user-desktop-helloworld` y `User Desktop` aparece en el pie de página y en el README.
- [ ] Todas las pruebas pasan y la revisión de los 12 factores no tiene hallazgos sin resolver.
- [ ] Todos los archivos entregables existen y son coherentes entre sí.