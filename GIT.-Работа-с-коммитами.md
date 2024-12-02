# Создание коммита

```bash
git add . 
git commit -m "Initial commit"
```

# Изменение коммитов
## Изменить последний коммит

Изменить последний коммит можно с помощью ключа `--amend`.
Пример с добавлением нового файла в предыдущий коммит: 
```bash
git commit -m 'initial commit'   # ошибочный коммит
touch forgotten_file             # создаем новый файл
git add forgotten_file           # добавляем в индекс
git commit --amend               # перезаписываем предыдущий индекс
```

# Отмена коммитов
## Отмена коммитов с помощью `revert` (безопасная)

`revert` создает новый коммит, отменяющий изменения в предыдущих коммитах.

```bash
git revert HEAD                # отменить последний коммит
git revert 70f130r --no-edit   # отменить коммит по хэштегу и оставить сообщение коммита, предложенное по умолчанию
git revert 70f130r^..HEAD --no-edit   # отменить диапазон коммитов, включая 70f130r
git revert 70f130r..HEAD --no-edit    # отменить диапазон коммитов, НЕ включая 70f130r
git revert 70f130r^..HEAD --no-commit # отменить диапазон коммитов, включая 70f130r, но не коммитить их
```

## Отмена коммитов с помощью `reset` (опасная)

`reset` отменяет коммит и удаляет его из истории.

```bash
git reset --hard HEAD^   # отменить последний коммит, удалить его из истории, удалить файлы из ФС
git reset --hard HEAD~1  # отменить последний коммит, удалить его из истории, удалить файлы из ФС
git reset --soft HEAD^   # отменить последний коммит, удалить его из истории, НЕ удалять файлы из ФС
```

## Отмена отмены
`git log` отмененный коммит не покажет, т.к. `git reset` перезаписывает историю. Используем `reflog `— журнал указателей на коммиты

```bash
git reflog --all           # Вывести все указатели на коммиты, в том числе и `reset`
git reset --hard 70f130r   # Указываем хэш удаленного коммита к которому хотим вернуться
```

# Объединение коммитов
## С помощью `rebase`

```console
$ git log --oneline

12dd94r (HEAD -> dev) Add .gitignore
386149r Fix
2815b2r Fix
9d33fer Edit README again
c98932r Edit README
4742f8r (master) Initial commit
```

```bash
git rebase -i HEAD~5   # интерактивный режим для работы с последними 5 коммитами
# или
git rebase -i <commit_hash>
# или
git rebase -i -- root  # интерактивный режим для работы со всеми доступными коммитами
```
```console
pick   c98932r Edit README
squash 9d33fer Edit README again
squash 2815b2r Fix
squash 386149r Fix
pick   12dd94r Add .gitignore
```
| Опции | Значение |
| --- | --- |
| **pick** | Коммит должен остаться |
| **squash** | Объеденить указанный коммит с предыдущим |
| **fixup** | То же, что и `squash`, но без ввода текста нового коммита |
| **reword** | Изменить сообщение коммита, не склеивая его |
| **drop** | Удалить коммит |

```console
$ git log --oneline

367cafr (HEAD -> dev) Add .gitignore
ca6484r Edit README
4742f8r (master) Initial commit
```

<img src="https://github.com/user-attachments/assets/f274ee45-0233-4d2e-a2ba-5c7607786336" width="500">

## С помощью `reset`

```bash
git reset --soft HEAD~5
git commit -m "Reset commits"
```
<img src="https://github.com/user-attachments/assets/169b55b3-da5e-43ba-9a91-806cc7f31bc2" width="500">

## С помощью `merge`

```console
$ git branch

  dev
* master
```
```bash
git merge --squash dev
git commit -m "Merge commits"
```
<img src="https://github.com/user-attachments/assets/1c61a781-2645-4092-b590-b57a5dffeb79" width="500">

# Перенос коммитов

```bash
git cherry-pick <хеш_коммита>
```
```bash
git cherry-pick f04346r fcca68r     # перенести указанные коммиты в текущую ветку
git cherry-pick f04346r^..fcca68r   # перенести диапазон коммитов (включая f04346r) в текущую ветку
```
```bash
git cherry-pick -e <хеш_коммита>   # (или -edit) — изменить сообщение коммита по умолчанию
git cherry-pick -n <хеш_коммита>   # (или -no-commit) — копирует только изменения, без самих коммитов

```


***

# Полезные ссылки
* [Основы Git - Операции отмены](https://git-scm.com/book/ru/v2/Основы-Git-Операции-отмены)
* [Git изнутри - Обслуживание репозитория и восстановление данных](https://git-scm.com/book/ru/v2/Git-изнутри-Обслуживание-репозитория-и-восстановление-данных)
* [Инструменты Git - Раскрытие тайн reset](https://git-scm.com/book/ru/v2/Инструменты-Git-Раскрытие-тайн-reset)
* [Gitrevisions](https://git-scm.com/docs/gitrevisions)
* [Инструменты Git - Перезапись истории](https://git-scm.com/book/ru/v2/Инструменты-Git-Перезапись-истории)