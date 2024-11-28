# Installation
* Download: [Git for all Platform](https://git-scm.com/downloads)
* Ubuntu:

```bash
sudo apt-get install git
```

* Other:

[GitHub Desktop](https://github.com/apps/desktop)

# Configuration

* Посмотреть все настройки
```
git config --list --show-origin
```

* Приоритет окружения (по убыванию)
```bash
--local # на уровне конкретного репозитория
--global # на уровне пользователя системы
--system # на уровне системы
```

* Основные параметры:
```
git config --global user.name "John Doe"
git config --global user.email "john@doe.com"
git config --global core.editor vim
git config --global color.ui auto
git config --global alias.st 'status'

git config --global merge.conflictstyle diff3
```

* Подробнее:
```
git help config
```

# Init
```
git init
git clone [url]
```

# Stage

```
git status
```

* Статусы файлов:

1. **unmodified** (не изменённые) — файлы, которые уже находятся в версионном контроле, но не были изменены.
2. **modified** (изменённые) — файлы, которые уже находятся в версионном контроле и были изменены.
3. **staged** (подготовленные к коммиту) — новые или существующие изменённые файлы, которые готовы, чтобы их закоммитить.

## Добавление файлов

```
git add [file] # добавить файл в индекс
git add --all # добавить все файлы в индекс
```

```
git commit -m "Initial commit"
```

* Добавление пустой директории

Для добавления пустой директории в индекс внутри директории необходимо создать файд **.gitkeep**

```bash
mkdit empty_folder
touch empty_folder/.gitkeep
```

## Удаление файлов

```bash
# удалить файл/директорию и обновить индекс
git rm <file_name>

# обновить индекс после удаления файл
rm <file_name>
git add <file_name>
# или 
git rm <file_name>

# обновить индекс после удаления директории с файлами
rm <folder_name>
git add -u
# или
git ls-files --deleted | xargs git rm

# удалить файл только из индекса
git rm --cached <file_name>
```

## Переименование / перемещение файла

```bash
# переименование / перемещение и обновление индекса
git mv old_name new_name

# обновление индекса
mv old_name new_name
git add old_name new_name
```