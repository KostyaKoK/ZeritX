
<div align="center">

<img src="https://github.com/KostyaKoK/ZeritX-Website/assets/icons/Logo-text.png" width="420" alt="ZERITX">

# ZERITX Engine

### Build worlds. Define the style.

**A 3D Engine for Anime-Style Games**

[![Version](https://img.shields.io/badge/version-0.3-white?style=flat-square&labelColor=111111)](https://github.com/KostyaKoK/ZeritX)
[![Godot](https://img.shields.io/badge/Godot-4.8-478CBF?style=flat-square&logo=godotengine&logoColor=white)](https://godotengine.org/)
[![CSharp](https://img.shields.io/badge/C%23-.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=flat-square)](#technical-information)

**[Website](https://kostyakok.github.io/ZeritX/)** · **[Repository](https://github.com/KostyaKoK/ZeritX)**

</div>

---

## 🇷🇺 Русский

## О проекте

**ZERITX** — специализированный 3D-движок и среда разработки для создания игр в аниме-стилистике.

Проект основан на исходном коде **Godot Engine 4.8** и ориентирован на использование **C# и .NET 10** в качестве основной платформы разработки игровой логики.

Главная идея ZERITX — создать собственную среду разработки, адаптированную под 3D-разработку, стилизованную графику и удобный рабочий процесс.

ZERITX — это не просто изменение внешнего вида Godot. Проект предусматривает собственный лаунчер, специализированную конфигурацию редактора, стартовые сцены и визуальные инструменты для создания аниме-игр.

> Проект находится в разработке. Некоторые возможности могут быть экспериментальными, незавершёнными или находиться в процессе интеграции.

## Возможности

### 1. ZERITX Launcher

Лаунчер предназначен для управления игровыми проектами и запуска редактора.

Основные возможности:

- Создание новых 3D C#-проектов.
- Список недавних проектов.
- Поиск по проектам.
- Запуск выбранного проекта в редакторе.
- Управление существующими проектами.

<div align="center">
<img src="Web/assets/screenshots/launcher.webp" width="100%" alt="ZERITX Launcher">
<br>
<sub>ZERITX Project Launcher</sub>
</div>

### 2. Специализированный 3D-редактор

Редактор адаптируется под создание исключительно 3D-игр.

Основное рабочее пространство включает:

- **3D Viewport** — просмотр и редактирование сцены.
- **Scene Hierarchy** — иерархия объектов.
- **Inspector** — свойства выбранных объектов.
- **File System** — файлы и ресурсы проекта.
- **Console** — сообщения и отладочный вывод.

Предусмотрена возможность организации панелей по принципу Unity: иерархия слева, инспектор справа, файловая система и консоль снизу.

<div align="center">
<img src="Web/assets/screenshots/editor-code.webp" width="100%" alt="ZERITX Editor">
<br>
<sub>ZERITX Editor — C# Development Workspace</sub>
</div>

### 3. C# / .NET 10

ZERITX ориентирован на C# как основной и единственный пользовательский язык игровой логики.

Основные направления:

- Использование Godot .NET.
- Создание проектов с C#-настройкой по умолчанию.
- Использование .NET 10.
- Удаление GDScript из пользовательских сценариев создания проектов и шаблонов.

2D-редактор и 2D-инструменты не входят в целевую концепцию ZERITX.

При этом UI-ноды `Canvas` и `Control` сохраняются для создания интерфейсов непосредственно внутри игр.

### 4. Anime Shader

Одна из ключевых особенностей ZERITX — специализированный шейдер для создания стилизованной аниме-графики.

Предусмотренные визуальные эффекты:

- Toon Shading — стилизованные тени с настройкой цвета.
- Highlights — блики на поверхности модели.
- Hair Highlight — отдельная полоса блика на волосах.
- Rim Light — контурное освещение.
- Glow — свечение.
- Outline — обводка 3D-моделей.

<div align="center">
<img src="Web/assets/screenshots/editor-shader.webp" width="100%" alt="ZERITX Anime Shader">
<br>
<sub>Anime Shader — Material Settings and 3D Viewport</sub>
</div>

### 5. Demo Scene

Новый проект предусматривает стартовую демонстрационную 3D-сцену с использованием фирменного аниме-шейдера.

Это позволит сразу после создания проекта изучить визуальные возможности движка и использовать сцену как отправную точку для собственной игры.

<div align="center">
<img src="Web/assets/screenshots/demo-scene.webp" width="100%" alt="ZERITX Demo Scene">
<br>
<sub>Demo Scene</sub>
</div>

### 6. Splash Screen & Loading Screen

ZERITX получает собственную визуальную идентичность.

Предусмотрены:

- Анимированная заставка ZERITX при запуске лаунчера.
- Анимированная заставка при запуске игр.
- Экран загрузки проекта.
- Возможность замены изображения экрана загрузки.

<div align="center">
<img src="Web/assets/screenshots/game-splash.webp" width="100%" alt="ZERITX Loading Screen">
<br>
<sub>ZERITX Project Loading Screen</sub>
</div>

## Техническая информация

| Компонент | Значение |
|---|---|
| Название | ZERITX Engine |
| Версия | 0.3 |
| Основа | Godot Engine 4.8 |
| Лицензия базового движка | MIT |
| Язык игровой логики | C# |
| Платформа .NET | .NET 10 |
| Основная специализация | 3D |
| Графический стиль | Anime / Stylized |
| Целевые платформы | Windows, Linux, macOS |

## Системные требования

Минимальные и рекомендуемые системные требования пока не опубликованы.

Они будут добавлены после тестирования сборок на целевых платформах.

## Установка и запуск

Публичные релизные сборки и подтверждённые инструкции по установке пока не опубликованы.

Ссылки на загрузку будут добавлены после подготовки соответствующих сборок.

## Быстрый старт

Предполагаемый рабочий процесс:

1. Запустить ZERITX Launcher.
2. Создать новый 3D C#-проект.
3. Открыть проект в редакторе.
4. Изучить демонстрационную сцену.
5. Настроить материалы и аниме-шейдер.
6. Начать разработку игровой логики на C#.

## История версий

| Версия | Название |
|---|---|
| **0.3** | Ты в аниме? Теперь — да. |
| **0.2** | Оно живое. Оно работает. Оно внутри. |
| **0.1** | Оно живое. Оно работает. Оно в ядре. |

Подробные списки изменений будут публиковаться отдельно.

## Дорожная карта

Основные направления дальнейшего развития:

- [ ] Развитие специализированного 3D-редактора.
- [ ] Развитие лаунчера проектов.
- [ ] Завершение C#-ориентированного рабочего процесса.
- [ ] Развитие фирменного аниме-шейдера.
- [ ] Улучшение стартовой демонстрационной сцены.
- [ ] Развитие системы заставок и экранов загрузки.
- [ ] Подготовка сборок для Windows, Linux и macOS.
- [ ] Публикация документации и системных требований.

Пункты отражают направления разработки и не являются обещанием сроков выпуска.

---

## Лицензия и благодарности

ZERITX основан на **Godot Engine**, который распространяется под лицензией MIT.

- [Godot Engine](https://godotengine.org/)
- [Исходный код Godot Engine](https://github.com/godotengine/godot)
- [Лицензия Godot Engine](https://godotengine.org/license/)

Лицензия базового движка не определяет автоматически лицензию собственных изменений и материалов ZERITX. Лицензия самого проекта будет указана отдельно.

---

## 🇬🇧 English

## About

**ZERITX** is a specialized 3D engine and development environment designed for creating anime-style games.

Built on the source code of **Godot Engine 4.8**, ZERITX focuses on **C# and .NET 10** as its primary game development platform.

The main goal is to create a dedicated development environment optimized for 3D workflows, stylized graphics, and a streamlined game development experience.

ZERITX is more than a visual modification of Godot. It introduces a dedicated launcher, a specialized editor configuration, starter scenes, and visual tools for anime-style game development.

> ZERITX is currently under development. Some features may be experimental, incomplete, or still being integrated.

## Features

### 1. ZERITX Launcher

A dedicated project launcher designed to manage and open game projects.

- Create new 3D C# projects.
- Browse recent projects.
- Search through projects.
- Launch projects in the editor.
- Manage existing projects.

### 2. Specialized 3D Editor

ZERITX focuses on 3D game development.

The editor workspace includes:

- **3D Viewport** — scene visualization and editing.
- **Scene Hierarchy** — scene object structure.
- **Inspector** — object properties.
- **File System** — project files and resources.
- **Console** — output and debugging messages.

The interface is designed around an organized panel layout inspired by professional game development environments.

### 3. C# / .NET 10

C# is the primary and only intended user-facing scripting language in ZERITX.

The development direction includes:

- Godot .NET integration.
- C#-configured project templates.
- .NET 10 support.
- Removing GDScript from ZERITX project creation workflows.

The 2D editor and 2D-specific tools are outside the project's target scope. `Canvas` and `Control` UI nodes remain available for in-game interfaces.

### 4. Anime Shader

A dedicated shader for stylized anime-inspired 3D graphics.

Planned visual effects include:

- Colored toon shadows.
- Surface highlights.
- Hair highlight bands.
- Rim lighting.
- Glow.
- Model outlines.

### 5. Demo Scene

New projects are designed to include a demonstration 3D scene featuring the ZERITX anime shader.

### 6. Splash Screen & Loading Screen

ZERITX has its own visual identity:

- Animated launcher splash screen.
- Animated game startup splash screen.
- Project loading screen.
- Replaceable loading-screen artwork.

## Technical Information

| Component | Value |
|---|---|
| Project | ZERITX Engine |
| Version | 0.3 |
| Engine Foundation | Godot Engine 4.8 |
| Base Engine License | MIT |
| Game Scripting | C# |
| .NET Platform | .NET 10 |
| Focus | 3D |
| Visual Style | Anime / Stylized |
| Target Platforms | Windows, Linux, macOS |

## System Requirements

Minimum and recommended system requirements have not been published yet.

They will be added after testing builds on the target platforms.

## Installation

Public release builds and verified installation instructions are not available yet.

Download links will be added when builds are ready for distribution.

## Quick Start

The intended workflow:

1. Launch ZERITX Launcher.
2. Create a new 3D C# project.
3. Open the project in the editor.
4. Explore the demo scene.
5. Customize materials and the anime shader.
6. Start developing game logic with C#.

## Version History

| Version | Release Title |
|---|---|
| **0.3** | You're in anime? Now you are. |
| **0.2** | It's alive. It works. It's inside. |
| **0.1** | It's alive. It works. It's in the core. |

Detailed release notes will be published separately.

## Roadmap

- [ ] Further development of the specialized 3D editor.
- [ ] Launcher improvements.
- [ ] Completion of the C#-oriented workflow.
- [ ] Anime shader development.
- [ ] Demo scene improvements.
- [ ] Splash screen and loading screen improvements.
- [ ] Windows, Linux, and macOS builds.
- [ ] Documentation and system requirements.

These items represent development goals, not guaranteed release dates.

## License & Acknowledgements

ZERITX is based on **Godot Engine**, which is distributed under the MIT License.

- [Godot Engine](https://godotengine.org/)
- [Godot Engine Source Code](https://github.com/godotengine/godot)
- [Godot Engine License](https://godotengine.org/license/)

The Godot Engine license does not automatically define the license for ZERITX's own modifications and assets. The project's own license will be specified separately.

---

<div align="center">

<img src="Web/assets/screenshots/logo.webp" width="320" alt="ZERITX Dot Logo">

### ZERITX

**Build worlds. Define the style.**

[Website](https://kostyakok.github.io/ZeritX/) · [GitHub Repository](https://github.com/KostyaKoK/ZeritX)

</div>
