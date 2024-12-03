## Добавление отложенного изменения

```bash
git stash push   # добавить отложенную запись
git stash        # короткая форма, push добавляется по умолчанию

git stash push -m "Edit README and hello.py file"     # добавить отложенное изменение с сообщением
git stash push -m "Edit README and hello.py file" -u  # добавить в отложенное изменение неотслеживаемые (новые) файлы
git stash push -m "Edit README and hello.py file" -a  # добавить в отложенное изменение игнорируемые (описанные в .gitignore) файлы
```

## Просмотр отложенных изменений

```console
$ git stash list   # вывести список сохраненных отложенных изменений

stash@{0}: On master: Edit README and hello.py file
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

* Восстановление неотслеживаемых файлов 
```bash
git stash -u                          # создаст отложенный stash-коммит с сохранением неотслеживаемых файлов
```
```console
$ git stash list   # вывести список сохраненных отложенных изменений

stash@{0}: On master: Edit README and hello.py file
stash@{1}: WIP on master: e8f9e8r Initial commit
stash@{2}: WIP on master: e8f9e8r Initial commit
```
```console
$ git log --oneline --graph stash@{0}   # неотслеживаемые файлы сохраняются в отдельный коммит, находим его

*-.   ce1386r (refs/stash) WIP on master: e8f9e8f Initial commit
|\ \
| | * 6569f4r untracked files on master: e8f9e8f Initial commit
| * a9dcber index on master: e8f9e8f Initial commit
|/
* e8f9e8r (HEAD -> master) Initial commit
```
В указанном примере неотслеживаемые файлы были сохранены в коммите `6569f4r untracked files on master: e8f9e8f Initial commit`
