# Propuesta de Proyecto: Dirty Fly

- **Materia:** Laboratorio y Programación 5to año (LPOO)
- **Integrante:** León López Gallo
- **Fecha:** 28/06/2026
- **Tecnologías base:** Java 17 / LibGDX 1.12.1

---

## 1. Introducción y Objetivo

El presente proyecto propone el diseño e implementación de un videojuego 2D de destreza y supervivencia urbana denominado **Dirty Fly**, desarrollado en **Java 17** utilizando el framework **LibGDX 1.12.1**.

La iniciativa articula de manera práctica e integradora los núcleos de aprendizaje de la especialidad: Programación Orientada a Objetos (LPOO), patrones de diseño de software interactivo, gestión manual del ciclo de vida en memoria, algoritmos de detección de colisiones, modelado físico elemental y persistencia en archivos locales sin recurrir a motores relacionales tradicionales.

### Objetivo Principal
Desarrollar un videojuego 2D funcional de tipo *endless runner* / arcade inspirado en las mecánicas de impulso de *Flappy Bird*. El jugador controla a una mosca que debe esquivar desechos y peligros urbanos en la Ciudad Autónoma de Buenos Aires, aplicando conceptos de física vectorial 2D, máquinas de estado y persistencia de puntajes.

---

## 2. Alcance del Proyecto

### 2.1 Alcance Mínimo (Funcionalidad Básica)
- **Niveles / Escenarios:** Implementación funcional de al menos 1 escenario urbano (*El Subte*).
- **Obstáculos y Amenazas:** Basura colgada/acumulada, cables pelados y ráfagas de aire en las vías.
- **Interfaz:** Menú principal, pantalla de juego activa (HUD con puntaje) y pantalla de *Game Over*.
- **Meta:** Superar la mayor distancia posible esquivando obstáculos sin colisionar.
- **Persistencia:** Almacenamiento local del récord de puntuación en un archivo plano (`.json` o `.txt`) mediante el sistema de archivos de Java/LibGDX (`Gdx.files.local`).

### 2.2 Alcance Deseado (Objetivo Extendido)
- **Niveles y Progresión:**
  - Incorporación del 2.º y 3.º escenario temático (*La Calle / Vía Pública* y *El Mercado / Feria Gastronómica*).
  - Dificultad progresiva con aumento gradual de la velocidad de desplazamiento de los obstáculos.
- **Mecánicas Avanzadas:**
  - Ítems recolectables (restos de comida descompuesta) que otorgan puntos adicionales o protección temporal contra impactos leves.
  - Ráfagas dinámicas de ventilación y nubes flotantes de aerosol insecticida.
- **Contenido Narrativo y Estético:**
  - Escenografía porteña en el ambiente.
  - Efectos de partículas 2D (humo, vapor, chispas) y diseño sonoro continuo para el vuelo y las colisiones.
- **Interfaz y Extras:**
  - Tabla de posiciones local (*High Scores*) con los 10 mejores puntajes guardados.
  - Selector de *skins* o aspectos visuales desbloqueables para la mosca.
  - Animación de despegue de la mosca.

---

## 3. Diseño del Juego y Ambientación

**Dirty Fly** sitúa al jugador en el rol de una mosca común de la Ciudad Autónoma de Buenos Aires, obligada a sobrevivir al hostil ecosistema metropolitano con una estética estilizada en *pixel art* inspirada en la identidad visual porteña.

### 3.1 Género y Mecánicas Principales
- **Género:** Videojuego arcade 2D de destreza y avance infinito (*endless runner*).
- **Control Single-Input:** Impulso vertical ascendente mediante teclado (barra espaciadora) o clic del mouse.
- **Física de Vuelo:** Simulación de gravedad constante que atrae al personaje hacia abajo y rotación dinámica del sprite según el ángulo de ascenso o caída.
- **Generación Procedural:** Obstáculos y basura que aparecen de forma continua en pantalla a distintas alturas.

### 3.2 Reglas de Juego
- **Condición de Victoria / Progreso:** Superar los récords de puntuación guardados en el historial local.
- **Condición de Derrota:** Colisionar contra cualquier obstáculo estático, ser impactado por amenazas letales o tocar los límites superior/inferior del mapa.
- **Gestión de Amenazas:** Anticipar patrones de movimiento de objetos móviles y calcular la inercia del vuelo frente a corrientes de aire.

### 3.3 Escenarios, Obstáculos y Amenazas

| Escenario | Ambientación | Obstáculos y Amenazas |
| :--- | :--- | :--- |
| **El Subte de Buenos Aires** | Túneles y andenes subterráneos | Cables pelados, bolsas en las vías, corrientes de aire de las formaciones |
| **La Calle / Vía Pública** | Calles y veredas porteñas | Contenedores de basura rebalsados, palomas en vuelo senoidal, peatones con insecticidas |
| **El Mercado / Feria Urbana** | Puestos gastronómicos | Ventiladores de techo, trampas de luz UV y matamoscas |

---

## 4. Arquitectura Técnica y Temas a Investigar

- **Soundtrack y Diseño Sonoro (FL Studio):** Composición de temas en bucle (*loop*) adaptados al ritmo de cada escenario y creación de efectos SFX (zumbido de alas, recolección de comida, impacto y *game over*).
- **Renderizado 2D en LibGDX:** Uso de `SpriteBatch`, manejo de texturas, cámaras ortográficas, sprites animados en *pixel art* y fondos multicapa (*Parallax Scrolling*).
- **Arquitectura de Software:**
  - **Máquina de Estados (State Pattern):** Separación modular entre `MainMenu`, `PlayState` y `GameOverState`.
  - **Física y Colisiones:** Uso de clases geométricas (`Rectangle`, `Circle`) de LibGDX para detección de impactos.
  - **Persistencia Local sin SQL:** Lectura y escritura en archivos planos (`.txt` o `.json`) mediante `Gdx.files.local`.
- **Gestión de Proyecto:** Control de versiones con **GitHub** y planificación de tareas/cronograma en **Notion**.
```[cite: 9.2]

*(Cuando hagas clic en **Save Page**, copiá la URL de esa página de la Wiki para ponerla en el `README.md`).*

---

### 2. Para `README.md` (en la raíz del proyecto)
Reemplazá el contenido del `README.md` que generó Liftoff por este (acordate de cambiar `TU_USUARIO` y `TU_REPOSITORIO` por los reales):

```markdown
# Dirty Fly

Videojuego 2D de destreza y supervivencia urbana (*endless runner* / arcade) inspirado en las mecánicas de impulso de *Flappy Bird*, ambientado en la Ciudad Autónoma de Buenos Aires. El jugador controla a una mosca que debe esquivar desechos, corrientes de aire y amenazas urbanas porteñas para lograr la mayor puntuación.

## Integrantes
- **León López Gallo** — Laboratorio y Programación Orientada a Objetos (5.º año)

## Tecnologías utilizadas
- **Lenguaje:** Java 17
- **Framework:** LibGDX 1.12.1 (plantilla *Classic*)
- **Módulos:** `core` (lógica del juego) y `lwjgl3` (lanzador de escritorio)
- **Build tool:** Gradle

## Documentación del proyecto
- **Propuesta formal en la Wiki:** [Ver Propuesta del Proyecto - Dirty Fly](https://github.com/TU_USUARIO/TU_REPOSITORIO/wiki/Propuesta-del-Proyecto---Dirty-Fly)

## Cómo clonar y ejecutar el proyecto

### Requisitos previos
- **JDK 17** o superior instalado y configurado en el sistema.

### Clonar el repositorio
```bash
git clone [https://github.com/TU_USUARIO/TU_REPOSITORIO.git](https://github.com/TU_USUARIO/TU_REPOSITORIO.git)
cd TU_REPOSITORIO