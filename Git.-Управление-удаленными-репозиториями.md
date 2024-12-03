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
git remote add new_repo https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git
```

## Просмотр удалённых репозиториев

```bash
git clone https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git
cd gitlab-examples.gitlab.io/
```
```console
$ git remote
origin

$ git remote -v
origin  https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git (fetch)
origin  https://gitlab.com/gitlab-examples/gitlab-examples.gitlab.io.git (push)
```

## Удаление подключенных репозиториев

```bash
git rm origin
```
