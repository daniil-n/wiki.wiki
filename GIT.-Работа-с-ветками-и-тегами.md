# Ветки
```bash
git log all   # посмотреть историю по всем веткам
git branch    # вывести список веток
```

## Создание веток

```bash
git branch develop        # создать ветку develop

git checkout develop      # перейти в ветку develop
git switch develop        # перейти в ветку develop

git checkout -b develop   # создать ветку develop и перейти в нее
git switch -c develop     # создать ветку develop и перейти в нее
```
```console
$ git branch

* develop
  master
```

## Удаление веток

```bash
git switch master       # переключение из ветки develop в master
git branch -d develop   # удаление ветки develop (выдаст предупреждение, если не вмержена)
git branch -D develop   # принудительное удаление ветки develop 
```

## Слияние веток

```bash
git checkout master     # переключаемся на ветку, в которую хотим вмержить изменения
git merge develop -m "Merge develop tree" 
git branch -d develop   # удаляем ненужную ветку
```
```bash
git merge --abort       # отмена слияния веток
```
```bash
git mergetool           # вызов графического редактора для решения конфликтов слияния
```

```bash
git cat-file -p <hash>   # посмотреть родительские ветки коммита
```

# Теги

```bash
git tag              # вывести список тегов
git tag -n           # вывести список тегов с сообщениями
git checkout <tag>   # переключиться на коммит, отмеченный тегом
git show <tag>       # вывести информацию о коммите, отмеченном тегом
```

Теги бывают двух видов — легковесные (от англ. «lightweight») и аннотированные (от англ. «annotated»).

**Легковесный тег** — это ссылка на определённый коммит. Для создания тега есть команда `git tag`
```bash
git tag v1.0          # создать тег на текущий коммит
git tag v0.9 a492c2r  # создать тег на определенный коммит
```
**Аннотированный тег** содержит в себе больше информации, чем просто хеш коммита, на который он ссылается. Он содержит сообщение с описанием тега, датой создания и именем автора.
```bash
git tag -a v1.1 -m "Version 1.1"   # создать аннотированный тег на текущий коммит

```