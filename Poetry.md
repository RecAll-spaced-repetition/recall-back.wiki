# Overview

> https://python-poetry.org/docs/

Poetry - это инструмент для управления зависимостями и упаковки в Python. Он позволяет вам объявлять библиотеки, от которых зависит ваш проект, и управлять ими (устанавливать / обновлять) за вас. Poetry предлагает `lockfile` для обеспечения повторяемости установки.

# Install

#### Linux, macOS, Windows (WSL)
```bash
curl -sSL https://install.python-poetry.org | python3 -
```

#### Windows (Powershell)
```bash
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

**С настраиваемой установкой** можно ознакомиться в документации: https://python-poetry.org/docs#installing-with-the-official-installer

## Дополнительная конфигурация

### 1. Нужно добавить `Poetry` в PATH

#### Linux, MacOS, WSL
```bash
$HOME/.local/bin
```

#### Windows
```bash
%APPDATA%\Python\Scripts
```

### 2. Выбор директории для виртуального окружения

По умолчанию Poetry создает виртуальную среду в {cache-dir}/virtualenvs. Вы можете изменить [cache-dir](https://python-poetry.org/docs/configuration/#cache-dir) значение отредактировав конфигурацию Poetry. Кроме того, вы можете использовать переменную [virtualenvs.in-project](https://python-poetry.org/docs/configuration/#virtualenvsin-project). Она нужна если вы хотите, чтобы виртуальное окружение находилось в папке проекта (*советую делать именно так). Можно выполнить следующую команду:
```bash
poetry config virtualenvs.in-project true
```

# Using guide
https://python-poetry.org/docs/basic-usage