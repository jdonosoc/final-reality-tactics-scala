# Final Reality Tactics

Motor de combate táctico por turnos desarrollado en **Scala**, inspirado en *Final Fantasy Tactics*. El proyecto fue diseñado e implementado aplicando principios **SOLID**, arquitectura **Modelo-Vista-Controlador (MVC)**, patrones de diseño orientados a objetos y pruebas unitarias exhaustivas con **MUnit**.

---

## 🛠️ Stack Tecnológico

* **Lenguaje y Build Tool:** Scala, sbt.
* **Testing y Calidad:** MUnit, cobertura de código (Line/Branch Coverage), Scaladoc.
* **Control de Versiones:** Git / GitHub (flujo de trabajo basado en ramas por entrega y *Pull Requests* con *Conventional Commits*).

---

## 🏗️ Arquitectura y Patrones de Diseño

El sistema separa estrictamente la lógica de dominio del flujo de control del juego mediante **MVC**, evitando cualquier dependencia directa desde las entidades del modelo hacia el controlador (`GameController`):

* **Double Dispatch (Sistema de Acciones):** Desambigua en tiempo de ejecución el tipo concreto de tres entidades simultáneas —fuente (`Source`), acción (`Action`) y objetivo (`Target`)— para ejecutar ataques, desplazamientos, equipamiento de armas, consumo de pociones y lanzamiento de hechizos sin recurrir a verificaciones de tipo (`isInstanceOf`).
* **Observer (Finalización de Partida):** Desacopla la detección de derrota de los bandos (`Player`) respecto al `GameController`, notificando automáticamente el término del juego en el instante en que todas las unidades de un equipo son derrotadas.
* **Factory Method (Creación de Entidades):** Encapsula la instanciación y configuración aleatoria de personajes, armas y pociones al inicializar los bandos de una partida.
* **Programador de Turnos (`TurnScheduler`):** Gestiona dinámicamente el orden de turnos mediante barras de acción individuales calculadas según el peso de cada unidad y su arma equipada ($weight_{char} + 0.5 \cdot weight_{weapon}$), resolviendo empates mediante prioridad por excedente acumulado.

---

## ⚙️ Componentes del Dominio

* **Unidades:**
  * *Personajes Comunes:* Caballero (*Knight*), Arquero (*Archer*) y Ladrón (*Thief*), con inventario propio y ranura de arma.
  * *Personajes Mágicos:* Mago Negro (*Black Mage*) y Mago Blanco (*White Mage*), con gestión de puntos de maná.
  * *Enemigos:* Unidades con atributos propios de ataque, defensa y peso.
* **Utilizables y Hechizos:**
  * *Armamento:* Espadas, dagas, arcos, varitas y bastones mágicos, sujetos a restricciones de compatibilidad por clase de personaje.
  * *Pociones:* Curación, Fortaleza, Maná y Fuerza Mágica (con modificador temporal sobre el siguiente hechizo).
  * *Magia:* Hechizos de magia oscura (*Trueno*, *Meteorito* con daño en área) y magia blanca (*Curación*, *Purificación*).
* **Mapa de Juego:** Grilla bidimensional compuesta por paneles (`Panel`) con coordenadas $(x, y)$, registro de unidades posicionadas y reconocimiento de casillas adyacentes.
* **Validación y Manejo de Excepciones:** Reglas de negocio protegidas mediante excepciones específicas (validación de adyacencia al moverse, puntos de vida positivos para actuar, maná suficiente, compatibilidad de armas y objetivos válidos por tipo de hechizo), capturadas y gestionadas desde el controlador.

---

# Final Reality Tactics (`mememon-jdonosoc`)

Motor de combate táctico por turnos desarrollado en **Scala**, inspirado en *Final Fantasy Tactics*. El proyecto fue diseñado e implementado aplicando principios **SOLID**, arquitectura **Modelo-Vista-Controlador (MVC)**, patrones de diseño orientados a objetos y pruebas unitarias con **MUnit**.

---

## 🛠️ Stack Tecnológico

* **Lenguaje y Build Tool:** Scala, sbt.
* **Testing y Calidad:** MUnit, cobertura de código (Line/Branch Coverage), Scaladoc.
* **Control de Versiones:** Git / GitHub (flujo de trabajo basado en ramas por entrega y *Pull Requests* con *Conventional Commits*).

---

## 🏗️ Arquitectura y Patrones de Diseño

El sistema separa estrictamente la lógica de dominio del flujo de control del juego mediante **MVC**, evitando cualquier dependencia directa desde las entidades del modelo hacia el controlador (`GameController`):

* **Double Dispatch (`model/actions/`):** Desambigua en tiempo de ejecución el tipo concreto de tres entidades simultáneas —fuente (`Source`), acción (`Action`) y objetivo (`Target`)— para ejecutar ataques, desplazamientos, equipamiento de armas, consumo de pociones y lanzamiento de hechizos sin recurrir a verificaciones de tipo (`isInstanceOf`).
* **Observer (`observer/`):** Desacopla la detección de derrota de los bandos (`Player`) respecto al `GameController`, notificando automáticamente la finalización de la partida en el instante en que todas las unidades de un equipo son derrotadas.
* **Factory Method (`factory/`):** Encapsula mediante fábricas especializadas (`characters/`, `potions/`, `weapons/`) la creación e inicialización aleatoria de personajes, armamento y consumibles al configurar cada partida.
* **Programador de Turnos (`model/combat/`):** Gestiona dinámicamente el orden de turnos mediante barras de acción individuales calculadas según el peso de cada unidad y su arma equipada ($weight_{char} + 0.5 \cdot weight_{weapon}$), resolviendo empates mediante prioridad por excedente acumulado.

---

## ⚙️ Componentes del Dominio

* **Unidades (`model/characters/`, `model/player/`):**
  * *Personajes Comunes:* Caballero (*Knight*), Arquero (*Archer*) y Ladrón (*Thief*), con inventario propio y ranura de arma.
  * *Personajes Mágicos:* Mago Negro (*Black Mage*) y Mago Blanco (*White Mage*), con gestión de puntos de maná.
  * *Enemigos:* Unidades con atributos propios de ataque, defensa y peso.
* **Utilizables y Hechizos (`model/items/`, `model/actions/`):**
  * *Armamento:* Espadas, dagas, arcos, varitas y bastones mágicos, sujetos a restricciones de compatibilidad por clase de personaje.
  * *Pociones:* Curación, Fortaleza, Maná y Fuerza Mágica (con modificador temporal sobre el siguiente hechizo).
  * *Magia:* Hechizos de magia oscura (*Trueno*, *Meteorito* con daño en área) y magia blanca (*Curación*, *Purificación*).
* **Mapa de Juego (`model/map/`):** Grilla bidimensional compuesta por paneles (`Panel`) con coordenadas $(x, y)$, registro de unidades posicionadas y reconocimiento de casillas adyacentes.
* **Validación y Manejo de Excepciones (`exceptions/`):** Reglas de negocio protegidas mediante excepciones específicas (validación de adyacencia al moverse, puntos de vida positivos para actuar, maná suficiente, compatibilidad de armas y objetivos válidos por tipo de hechizo), capturadas y gestionadas desde `controller/`.

---

## 🗂️ Estructura del Proyecto

```text
mememon-jdonosoc/
├── project/                       # Configuración de plugins y versión de sbt
├── src/
│   ├── main/
│   │   └── scala/
│   │       ├── controller/        # GameController y gestión del flujo de turnos
│   │       ├── exceptions/        # Excepciones personalizadas de reglas del juego
│   │       ├── factory/           # Fábricas para creación aleatoria de entidades
│   │       │   ├── characters/    # Fábrica de personajes
│   │       │   ├── potions/       # Fábrica de pociones
│   │       │   └── weapons/       # Fábrica de armamento
│   │       ├── model/             # Entidades y lógica del dominio
│   │       │   ├── actions/       # Jerarquía de acciones y Double Dispatch
│   │       │   ├── characters/    # Personajes comunes, mágicos y enemigos
│   │       │   ├── combat/        # Programador de turnos (TurnScheduler)
│   │       │   ├── items/         # Armamento y pociones
│   │       │   ├── map/           # Grilla y paneles adyacentes
│   │       │   └── player/        # Gestión de bandos y estado de derrota
│   │       └── observer/          # Patrón Observer para notificación de fin de partida
│   └── test/
│       └── scala/
│           ├── controller/        # Tests de flujo de turnos, acciones y excepciones
│           ├── factory/           # Tests de creación aleatoria de entidades
│           └── model/             # Tests unitarios y casos de borde del dominio
├── build.sbt                      # Dependencias y configuración de compilación
└── README.md
