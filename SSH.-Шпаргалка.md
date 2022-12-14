## Генерация ключа
* **Генерация SSH-ключа [с определенным алгоритмом генерации ключей]**
```bash
ssh-keygen [-t (rsa -b (2048|4096)|ecdsa -b (256|384|521)|ed25519)] [-f $PATH_TO_KEY]
```
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/new_key_rsa
```

* **Получение публичного ключа из приватного**
```bash
ssh-keygen -y -f $PATH_TO_PRIVATE_KEY
```
```bash
ssh-keygen -y -f ~/.ssh/new_key_rsa
```

* **Получение слепка (fingerprint) ключа**
```bash
ssh-keygen -l -f $PATH_TO_PRIVATE_KEY
```
```bash
ssh-keygen -l -f ~/.ssh/new_key_rsa
```
---
## Подключение к серверу

* **Подключение к серверу** _[под именем пользователя ubuntu, порт TCP/22 по умолчанию]_
```bash
ssh [$USER@]$HOST
```
```bash
ssh ubuntu@8.8.8.8
```

* **Подключение к серверу с указанием нестандартного порта** 
```bash
ssh -p $port [$USER@]$HOST
```
```bash
ssh -p 2200 ubuntu@8.8.8.8
```

* **Вызов команды на сервере** _[под именем пользователя ubuntu]_
```bash
ssh [$USER@]$HOST $COMMAND
```
```bash
ssh ubuntu@8.8.8.8 whoami
```

* **Подключение к серверу с указанием ключа** 
```bash
ssh -i $PK_PATH [$USER@]$HOST
```
```bash
ssh -i ~/.ssh/new_key_rsa ubuntu@8.8.8.8
```

---
## Forwarding

* **Local TCP forwarding** 
<img src="https://user-images.githubusercontent.com/13807126/207640596-d40d3497-45b6-4c6d-bb5f-b9f120fa3a97.png" width="700">
Имеем удаленный сервер «host2» с неким приложением, допустим, PostgreSQL server, которое принимает TCP-соединения на порту 5432. При этом вполне логично, что на этом сервере стоит файрвол, который прямых соединений извне на порт 5432 не разрешает, но при этом есть доступ по SSH (по-умолчанию порт 22, рекомендую его изменить). Требуется подключиться с нашего рабочего места «host1» клиентским приложением к серверу PostgreSQL на «host2».

```bash
ssh -L $PORT:$LOCALHOST:$PORT [$USER@]$HOST
```
```bash
ssh -L 9999:127.0.0.1:5432 ubuntu@8.8.8.8
```

Теперь на «LOCALHOST» мы можем соединяться с PostgreSQL сервером через локальный порт 9999
```bash
psql -h localhost -p 9999 -U postgres
```