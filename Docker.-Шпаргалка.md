# Полезные советы по Docker

## docker prune

### Очистить все не связанные с контейнерами ресурсы (в том числе образы, контейнеры, тома и сети)

```bash
docker system prune
```

### Удалить все остановленные контейнеры и неиспользуемые образы

```bash
docker system prune -a
```

***

## Удаление образов Docker
### Удаление одного или нескольких конкретных образов

```bash
docker images        # вывести список образов
docker images -a     # список образов включая промежуточные слои
docker rmi <ID> <ID> # удаление указанных образов
```

### Удаление образов, не привязанных к контейнеру

```bash
docker images -f dangling=true # вывести список несвязанных образов (слоев)
docker images purge            # очистить несвязанные образы (слои)
```

### Удаление образов по шаблону

```bash
docker images -a | grep "pattern" | awk '{print $3}' | xargs docker rmi
```

### Удаление всех образов

```bash
docker rmi $(docker images -a -q)
```

***

## Удаление контейнеров
### Удаление одного или нескольких конкретных контейнеров

```bash
docker ps -a                   # список всех контейнеров
docker rm <ID_Name> <ID_Name>  # удалить указанные контейнеры
```

### Удаление контейнера при выходе

```bash 
docker run --rm <image_name>
```

### Удаление всех контейнеров, из которых выполнен выход

```bash
docker ps -a -f status=exited                 
docker rm $(docker ps -a -f status=exited -q)
```

### Удаление контейнеров с использованием нескольких фильтров

```bash
docker ps -a -f status=exited -f status=created
docker rm $(docker ps -a -f status=exited -f status=created -q)
```

### Удаление контейнеров по шаблону

```bash
docker ps -a |  grep "pattern"
docker ps -a | grep "pattern" | awk '{print $3}' | xargs docker rmi
```

### Остановка и удаление всех контейнеров

```bash
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```

***

## Удаление томов
### Удаление одного или нескольких томов — Docker 1.9 и выше

```bash
docker volume ls
docker volume rm <volume_name> <volume_name>
```

### Удаление несвязанных томов - Docker 1.9 и выше

```bash
docker volume ls -f dangling=true
docker volume prune
```

### Удаление контейнера и его тома

```bash
docker rm -v <container_name>
```

***
# Источник
* [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes-ru)