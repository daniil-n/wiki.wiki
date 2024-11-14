# .gitignore
В корне репозитория создаем файл .gitignore

```gitignore
# комментарий

# игнорировать файлы с расширением .txt в корне репозитория
/*.txt

# игнорировать все файлы с расширением .log, кроме sample.log
*.log 
!sample.log

# игнорировать директорию "useless" и ее содержимой
useless/ 
```

```
git help gitignore
```

Полезные ссылки:
* [gitignore.io](https://gitignore.io)
* [gitignore documentatio](https://git-scm.com/docs/gitignore)

# exclude
Расположение файла:
```
.git/info/exclude
```
Синтаксис аналогичен gitignore