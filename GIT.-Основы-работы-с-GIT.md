# Installation
* Download: [Git for all Platform](https://git-scm.com/downloads)
* Ubuntu:
```bash
sudo apt install git
```

* Other:

[GitHub Desktop](https://github.com/apps/desktop)

# Configuration

* Посмотреть все настройки
```git
git config --list --show-origin
```

* Приоритет окружения (по убыванию)
```bash
--local # на уровне конкретного репозитория
--global # на уровне пользователя системы
--system # на уровне системы
```

* Основные параметры:
```git
git config --global user.name "John Doe"
git config --global user.email "john@doe.com"
git config --global core.editor vim
git config --global color.ui auto
git config --global alias.st 'status'
```

* Подробнее:
```git
git help config
```

# Init
```git
git init
git clone [url]
```

# Stage

```git
git status
```

* Статусы файлов:

1. **unmodified** (не изменённые) — файлы, которые уже находятся в версионном контроле, но не были изменены.
2. **modified** (изменённые) — файлы, которые уже находятся в версионном контроле и были изменены.
3. **staged** (подготовленные к коммиту) — новые или существующие изменённые файлы, которые готовы, чтобы их закоммитить.


```git
git add [file] # добавить файл в индекс
git add --all # добавить все файлы в индекс
```

```git
git commit -m "Initial commit"
```
