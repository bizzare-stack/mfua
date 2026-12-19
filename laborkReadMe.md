# README.md — Лабораторные работы по Docker

---

## Оглавление

- [Лабораторная работа №1 — Привет, Docker! 🐳](#лабораторная-работа-1--привет-docker-)
- [Лабораторная работа №2 — Статический сайт на веб-сервере Nginx](#лабораторная-работа-2--статический-сайт-на-веб-сервере-nginx)
- [Лабораторная работа №3 — Простое приложение на Python](#лабораторная-работа-3--простое-приложение-на-python)
- [Лабораторная работа №4 — Flask+Python (мини-проект)](#лабораторная-работа-4--flaskpython-мини-проект)
- [Лабораторная работа №5 — Приложение на C# (.NET) с публикацией](#лабораторная-работа-5--приложение-на-c-net-с-публикацией)
- [Лабораторная работа №6 — Консольное приложение на C++](#лабораторная-работа-6--консольное-приложение-на-c)
- [Лабораторная работа №7 — Консольное приложение на C++ и FTXUI](#лабораторная-работа-7--консольное-приложение-на-c-и-ftxui)
- [Лабораторная работа №8 — Wow - консольное псевдографическое приложение на C++ и FTXUI](#лабораторная-работа-8--wow---консольное-псевдографическое-приложение-на-c-и-ftxui)
- [Лабораторная работа №9 — Оконное приложение на C++ и FLTK](#лабораторная-работа-9--оконное-приложение-на-c-и-fltk)
- [Лабораторная работа №10 — Приложение на Rust](#лабораторная-работа-10--приложение-на-rust)

---

## Лабораторная работа №1 — Привет, Docker! 🐳

**Тема:** Создание простейшего `Dockerfile` на базе Alpine Linux и запуск контейнера.

**Папка проекта:** [`hello-world/`](/hello-world/)

**Файлы:**
- [`hello-world/Dockerfile`](/hello-world/Dockerfile)

**Краткое описание:** создан `Dockerfile` с базовым образом `alpine:latest` и командой `CMD ["echo", "Привет, Docker! 🐳"]`. Образ собран командой `docker build -t hello-world .`, контейнер запущен командой `docker run --rm hello-world`.

![Результат ЛР №1](/docker/images/hello_docker.png)

---

## Лабораторная работа №2 — Статический сайт на веб-сервере Nginx

**Тема:** Контейнеризация статического сайта на веб-сервере Nginx.

**Папка проекта:** [`my-website/`](/my-website/)

**Файлы:**
- [`my-website/Dockerfile`](/my-website/Dockerfile)
- [`my-website/index.html`](/my-website/index.html)

**Краткое описание:** [Описание: базовый образ nginx, копирование статики в `/usr/share/nginx/html`, проброс порта, сборка и запуск.]

**Результат:**

![Результат ЛР №2](/docker/images/dockerstaticnginx.png)

---

## Лабораторная работа №3 — Простое приложение на Python

**Тема:** Контейнеризация простого консольного приложения на Python.

**Папка проекта:** [`my-python-app/`](/my-python-app/)

**Файлы:**
- [`my-python-app/Dockerfile`](/my-python-app/Dockerfile)
- [`my-python-app/app.py`](/my-python-app/app.py)

**Краткое описание:** [Описание: базовый образ python, копирование скрипта, команда запуска, сборка и запуск.]

**Результат:**

![Результат ЛР №3](/docker/images/pythondocker.png)

---

## Лабораторная работа №4 — Flask+Python (мини-проект)

**Тема:** Контейнеризация веб-приложения на Flask (Python).

**Папка проекта:** [`simple_flask_app/`](/simple_flask_app/)

**Файлы:**
- [simple_flask_app/Dockerfile`](/simple_flask_app/Dockerfile)
- [`simple_flask_app/app.py`](/simple_flask_app/app.py)
- [`simple_flask_app/requirements.txt`](/simple_flask_app/requirements.txt)
- [`simple_flask_app/...`](/simple_flask_app/.dockerignore)

**Краткое описание:** [Описание: базовый образ python, установка зависимостей из `requirements.txt`, копирование приложения, проброс порта 5000, сборка и запуск.]

**Результат:**

![Результат ЛР №4](/docker/images/pythonFlask.png)

---

## Лабораторная работа №5 — Приложение на C# (.NET) с публикацией

**Тема:** Контейнеризация приложения на C# (.NET) с предварительной публикацией.

**Папка проекта:** [`MyApp/`](/MyApp/)

**Файлы:**
- [`MyApp/Dockerfile`](/MyApp/Dockerfile)
- [`MyApp/Myapp.csproj`](/MyApp/MyApp.csproj)
- [`MyApp/Program.cs`](/MyApp/Program.cs)

**Краткое описание:** [Описание: многоступенчатая сборка, `dotnet publish`, базовый образ `mcr.microsoft.com/dotnet/runtime` или `aspnet`, копирование опубликованных файлов, команда запуска.]


**Результат:**

![Результат ЛР №5](/docker/images/cnet.png)

---

## Лабораторная работа №6 — Консольное приложение на C++

**Тема:** Контейнеризация консольного приложения на C++.

**Папка проекта:** [`cpp-docker/`](/cpp-docker/)

**Файлы:**
- [`cpp-docker/Dockerfile`](/cpp-docker/Dockerfile)
- [`cpp-docker/main.cpp`](/cpp-docker/hello.cpp)

**Краткое описание:** [Описание: базовый образ с g++, компиляция `main.cpp`, запуск бинарника, сборка и запуск.]


**Результат:**

![Результат ЛР №6](/docker/images/Cplpl.png)

---

## Лабораторная работа №7 — Консольное приложение на C++ и FTXUI

**Тема:** Контейнеризация консольного приложения на C++ с использованием библиотеки FTXUI.

**Папка проекта:** [`cpp-ftxui/`](/cpp-ftxui/)

**Файлы:**
- [`cpp-ftxui/Dockerfile`](/cpp-ftxui/Dockerfile)
- [`cpp-ftxui/main.cpp`](/cpp-ftxui/main.cpp)
- [`cpp-ftxui/CMakeLists.txt`](/cpp-ftxui/CMakeLists.txt)

**Краткое описание:** [Описание: базовый образ с g++ и зависимостями FTXUI, сборка приложения, запуск с `-t` для TTY, сборка и запуск.]

**Результат:**

![Результат ЛР №7](/docker/images/CppFTXUI.png)

---

## Лабораторная работа №8 — Wow - консольное псевдографическое приложение на C++ и FTXUI

**Тема:** Контейнеризация консольного псевдографического приложения "Wow" на C++ и FTXUI.

**Папка проекта:** [`ftxui-wow/`](/ftxui-wow/)

**Файлы:**
- [`ftxui-wow/Dockerfile`](/ftxui-wow/Dockerfile)
- [`ftxui-wow/main.cpp`](/ftxui-wow/main.cpp)
- [`ftxui-wow/CMakeLists.txt`](/ftxui-wow/CMakeLists.txt)

**Краткое описание:** [Описание: базовый образ с g++ и FTXUI, сборка псевдографического приложения, запуск с `-t` для TTY, сборка и запуск.]


**Результат:**

![Результат ЛР №8](/docker/images/wowapp.png)

---

## Лабораторная работа №9 — Оконное приложение на C++ и FLTK

**Тема:** Контейнеризация оконного приложения на C++ с использованием библиотеки FLTK.

**Папка проекта:** [`cpp-fltk/`](/cpp-fltk/)

**Файлы:**
- [`cpp-fltk/Dockerfile`](/cpp-fltk/Dockerfile)
- [`cpp-fltk/main.cpp`](/cpp-fltk/main.cpp)
- [`cpp-fltk/CMakeLists.txt`](/cpp-fltk/CMakeLists.txt)

**Краткое описание:** [Описание: базовый образ с g++ и FLTK, сборка оконного приложения, проброс X11-сокета (`-e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix`), сборка и запуск.]

**Результат:**

![Результат ЛР №9](/docker/images/windowapp.png)
![Результат ЛР №9](/docker/images/windowapp1.png)
---

## Лабораторная работа №10 — Приложение на Rust

**Тема:** Контейнеризация приложения на Rust с использованием многоступенчатой сборки (`multi-stage build`).

**Папка проекта:** [`rust-docker/`](/rust-docker/)

**Файлы:**
- [`rust-docker/Dockerfile`](/rust-docker/Dockerfile)
- [`rust-docker/Cargo.toml`](/rust-docker/Cargo.toml)
- [`rust-docker/src/main.rs`](/rust-docker/src/main.rs)

**Краткое описание:** создано Rust-приложение с выводом сообщений в `stderr` и `stdout`. Образ собран в две стадии: `rust:latest` для компиляции и `debian:bookworm-slim` для запуска. Бинарник называется `rust-app` (согласно `name` в `Cargo.toml`). Образ собран командой `docker build -t hello-rust .`, контейнер запущен командой `docker run --rm hello-rust`.


**Результат:**

![Результат ЛР №10](/docker/images/rustapp.png)

---

