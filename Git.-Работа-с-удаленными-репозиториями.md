## Клонирование репозитория

```bash
# клонировать репозиторий в новую директоию
git clone https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git
# клонировать репозиторий в директоию new_dir
git clone https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git new_dir
```

## Пример работы с другими транспортными протоколами 

```bash
git clone ssh://user@somehost:port/~user/repository
git clone git@gitlab.com:gitlab-examples/gitlab-examples.gitlab.io.git
git clone http://user@somehost:port/~user/repository/project.git
git clone file:///home/username/project myrepo
```

## Добавление удалённых репозиториев 

```bash
# по умолчанию новому репозиторию присваивается имя origin  
git remote add https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git

# но можно задать своё (new_repo)
git remote add new_repo https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git
```

## Просмотр удалённых репозиториев

```console
$ git remote
new_repo
origin

$ git remote -v
new_repo        https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git (fetch)
new_repo        https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git (push)
origin  https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git (fetch)
origin  https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git (push)
```
* **fetch** – откуда получать изменения;
* **push** – куда загружать изменения.

## Удаление подключенных репозиториев

```bash
git rm new_repo
```

## Получение и отправка изменений

```bash
git pull    # получить изменения и применить их

git fetch   # получить изменения, но не применять
git merge   # применить
```
`git pull` является комбинацией команд `git fetch` и `git merge`.

### Отправка
```bash
git push          # отправка текущей ветки 
git push --all    # отправка всех веток 
git push --tags   # отправка тегов
```

Возможные ошибки:
```console
$ git push

fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master
```
```bash
git push --set-upstream origin master
```


