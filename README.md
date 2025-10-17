<a id="readme-top"></a>

<div align="center">
  <a href="https://github.com/miluivits/Dungeon-Crawl">
    <img src="https://via.placeholder.com/80x80.png?text=DC" alt="Logo" width="80" height="80">
  </a>

  <h3 align="center">Dungeon Crawl</h3>

  <p align="center">
    A JavaFX-based roguelike adventure with dynamic gameplay and robust DevOps integration plans.
    <br />
    <a href="https://github.com/miluivits/Dungeon-Crawl"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/miluivits/Dungeon-Crawl">View Demo</a>
    &middot;
    <a href="https://github.com/miluivits/Dungeon-Crawl/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/miluivits/Dungeon-Crawl/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

## Table of Contents
- [About The Project](#about-the-project)
  - [Built With](#built-with)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
- [Roadmap](#roadmap)

## About The Project

Dungeon Crawl is a 2D roguelike game built with **JavaFX**, featuring dynamic levels, diverse NPCs, and a rich item system. Designed with **OOP principles** and a maintainable codebase, it offers engaging gameplay with enemies, followers, and special abilities. The project is poised for scalability with a planned **DevOps infrastructure** to streamline development and deployment.

### Why Dungeon Crawl?
- **Engaging Gameplay**: Explore thematic levels, battle unique enemies, and utilize special abilities.
- **Scalable Architecture**: Clean, refactored code ready for enterprise-grade enhancements.
- **DevOps Ready**: Future-focused with CI/CD and containerization plans.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![Java][Java]][Java-url]
* [![JavaFX][JavaFX]][JavaFX-url]
* [![Maven][Maven]][Maven-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites
- Java 11 or higher
- JavaFX SDK
- Maven
  ```sh
  mvn --version
  ```

### Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/miluivits/Dungeon-Crawl.git
   ```
2. Navigate to the project directory:
   ```sh
   cd Dungeon-Crawl
   ```
3. Install dependencies:
   ```sh
   mvn clean install
   ```
4. Run the game:
   ```sh
   mvn javafx:run
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

- **Move**: Arrow keys
- **Special Ability**: Press `SPACE` to activate (e.g., AOE attack, transformation)
- **Interact**: Use `E` to engage with NPCs or items
- **Explore**: Navigate through thematic levels (dungeon, forest) with preserved stats and inventory

For more details, see the [project documentation](https://github.com/miluivits/Dungeon-Crawl).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

- [x] Complete all first sprint tasks
- [x] Refactor codebase for maintainability
- [x] Add diverse NPCs, items, and levels
- [ ] Implement CI/CD pipeline with GitHub Actions for automated testing and deployment
- [ ] Containerize the application using Docker
- [ ] Set up Kubernetes for scalable deployment
- [ ] Integrate automated code quality checks (e.g., SonarQube)
- [ ] Establish monitoring and logging with tools like Prometheus and Grafana

See the [open issues](https://github.com/miluivits/Dungeon-Crawl/issues) for proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[Java]: https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=java&logoColor=white
[Java-url]: https://www.java.com/
[JavaFX]: https://img.shields.io/badge/javafx-%23007396.svg?style=for-the-badge&logo=java&logoColor=white
[JavaFX-url]: https://openjfx.io/
[Maven]: https://img.shields.io/badge/maven-%23C71A36.svg?style=for-the-badge&logo=apache-maven&logoColor=white
[Maven-url]: https://maven.apache.org/
