# SeniorShield - Landing Page

Landing Page responsive desarrollada como parte del proyecto **SeniorShield** para el curso **1ASI0784 - HCI for UX Design** (ciclo 2026-20, Semana 15) de la **Universidad Peruana de Ciencias Aplicadas (UPC)**, presentada por el **Grupo 2**.

**Enlace de despliegue (GitHub Pages):** <https://tvpu.github.io/landing-page-seniorshield/> \
Descripción del proyecto

**SeniorShield** es una solución de ciberseguridad asistida y accesibilidad digital diseñada para proteger a **adultos mayores (+60)** frente a estafas de ingeniería social (*phishing*, *smishing* y suplantación de identidad) en **WhatsApp** y **SMS**, mediante una burbuja flotante con semáforo de riesgo y supervisión familiar colaborativa (*Human-in-the-Loop*).

Esta Landing Page materializa las **30 Historias de Usuario (HU) *core*** priorizadas en el *Product Backlog* (de un total de 48 HU agrupadas en 6 épicas), manteniendo trazabilidad directa con la investigación de *needfinding*, el *Lean UX Canvas*, los prototipos en Figma y la validación con usuarios reales.

### Características principales

* **Simulador interactivo dual:** Incluye **Modo Adulto Mayor** (detección visual con semáforo de riesgo) y **Modo Supervisor** (gestión y acompañamiento familiar).

* **Sistema visual y accesibilidad (WCAG 2.2):**

  * Paleta basada en la regla **60-30-10** (`#F8F9FA`, `#1A365D` y semáforo `#D32F2F`, `#F57C00`, `#388E3C`).

  * Tipografía *sans-serif* con tamaño mínimo de **18 px** para lectura cómoda.

  * **Modo de alto contraste** (`#000000`, `#FFFFFF`, `#FFD600`).

  * Estructura semántica en HTML5, textos alternativos en recursos gráficos y subtítulos (`subtitulos.vtt`) para el video tutorial (`TutorialSenior.mp4`).

* **Adaptabilidad (*Responsive Design*):** Interfaz ajustada para **Desktop**, **Tablet** y **Mobile** sin pérdida de contenido ni funcionalidad.

* **Interactividad y validación:** Lógica en JavaScript para navegación, simulación de alertas, validación de formularios y retroalimentación inmediata al usuario.

## Tecnologías utilizadas

* **HTML5:** Estructuración semántica del documento y componentes accesibles.

* **CSS3:** Estilos visuales, jerarquía tipográfica, modo de alto contraste y diseño *responsive* (`css/styles.css`).

* **JavaScript:** Lógica de interacción, simulador dual, validaciones y eventos en el lado del cliente (`js/main.js`).

## Marco metodológico y normativo

* **Metodologías:** Lean UX, Diseño Centrado en el Usuario (DCU) y prácticas ágiles (MoSCoW y *Planning Poker*).

* **Estándares y guías:** ISO 9241-210:2019, ISO 9241-11:2018, WCAG 2.2, Material Design, Human Interface Guidelines (HIG) y heurísticas de Nielsen.

* **Normativa:** Ley N.° 29733 (Ley de Protección de Datos Personales - Perú).

## Validación del producto

* **Pruebas de aceptación:** **30/30** pruebas aprobadas (27 aprobadas inicialmente y 3 corregidas: PA-06, PA-11 y PA-19).

* **Evaluación de usabilidad (40 participantes):** 15 familiares, 14 adultos mayores y 11 asesores institucionales.

  * **Tasas de éxito por tarea:** 95.00 % (Tarea 1), 97.50 % (Tarea 2) y 87.50 % (Tarea 3).

  * **Puntaje SUS global:** **62.75 / 100** (60.54 en adultos mayores, 63.83 en familiares y 64.09 en asesores), identificando oportunidades de mejora en la visibilidad del simulador, el cambio a Modo Supervisor y el acceso a privacidad/contacto en móvil.

## Estructura del repositorio

```
landing-page-seniorshield-main/
├── css/
│   └── styles.css          # Hoja de estilos principal y modo alto contraste
├── js/
│   └── main.js             # Lógica del simulador, interacción y validaciones
├── pages/images/             # Recursos gráficos y audiovisuales
│   ├── hero.png
│   ├── logo.jpg
│   ├── proyecto.jpg
│   ├── servicios.jpg
│   ├── TutorialSenior.mp4
│   └── subtitulos.vtt
├── docs/
│   └── README.md           # Documentación del proyecto
└── index.html              # Documento principal de la Landing Page

```

## Instrucciones de ejecución en entorno local

1. **Clonar el repositorio:**

   ```
   git clone https://github.com/tvpu/landing-page-seniorshield.git
   
   ```

2. **Acceder al directorio del proyecto:**

   ```
   cd landing-page-seniorshield-main
   
   ```

3. **Ejecutar la aplicación:**
   Abre `index.html` directamente en tu navegador web o utiliza una extensión de servidor local (como *Live Server* en Visual Studio Code) para una visualización óptima.

## Créditos y equipo de desarrollo (Grupo 2)

| Integrante | Código de Estudiante | Carrera | GitHub | 
| ----- | ----- | ----- | ----- | 
| Hiram Javier Luk Albitres | U202510151 | Ingeniería de Software | <https://github.com/lukuritas> | 
| Joaquin Luna Campos | U202518263 | Ingeniería de Software | <https://github.com/Tvpu> | 
| Johann Málik Fuero Ccaulla | U20251F217 | Ingeniería de Software | <https://github.com/johanfcc1334> | 
| Jorge Joel Alejandro Cachay Rojas | U202513491 | Ingeniería de Software | <https://github.com/AleJop58> | 
| Manuel Santiago Banda Cuba | U20251F298 | Ingeniería de Sistemas | <https://github.com/osculord3> | 
| Samuel Valerio Arias Rojas | U20251D057 | Ingeniería de Sistemas | <https://github.com/SamuelAriTD> | 

## Institución y licencia

Este proyecto ha sido desarrollado exclusivamente con fines académicos para la **Universidad Peruana de Ciencias Aplicadas (UPC)**, en el marco del curso **1ASI0784 - HCI for UX Design (ciclo 2026-20)**. Su uso, distribución y modificación están restringidos al ámbito educativo y de evaluación académica.
