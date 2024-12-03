## Добавление отложенного изменения

```bash
git stash push   # добавить отложенную запись
git stash        # короткая форма, push добавляется по умолчанию

git stash push -m "New stash commit"     # добавить отложенное изменение с сообщением
git stash push -m "New stash commit" -u  # добавить в отложенное изменение неотслеживаемые (новые) файлы
git stash push -m "New stash commit" -a  # добавить в отложенное изменение игнорируемые (описанные в .gitignore) файлы
```

## Просмотр отложенных изменений

```console
$ git stash list   # вывести список сохраненных отложенных изменений

stash@{0}: On master: New stash commit
stash@{1}: WIP on master: e8f9e8r Initial commit
stash@{2}: WIP on master: e8f9e8r Initial commit
```
```bash
git show stash@{0}
```

## Применение отложенных изменений
```bash
git stash pop             # применяет последний stash-коммит
git stash pop stash@{0}   # указываем явно, какой stash-коммит применить

git stash apply           # применяет последний stash-коммит, но оставляет его в списке (для повторного применения в будущем)

git stash branch <имя_новой_ветки> <ссылка_на_стэш>   # создает новую ветку из указанного stash-коммита
```

***

## Полезные материалы:

* [Инструменты Git - Припрятывание и очистка](https://git-scm.com/book/ru/v2/Инструменты-Git-Припрятывание-и-очистка)
* [Принцип работы команды git stash ](https://www.atlassian.com/ru/git/tutorials/saving-changes/git-stash#how-git-stash-works)