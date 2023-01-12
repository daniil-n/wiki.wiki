## for
### Обобщенный синтаксис оператора for

```bash
for variable in list
do
    ...
done
```
```bash
for (( start ; condition ; iteration )) ; do
    ...
done
```
---
## while
Цикл `while` используется для выполнения заданного набора команд до тех пор, пока данное условие оценивается как правда.
### Обобщенный синтаксис while

```bash
while condition
do
    ...
done
```
---
## until
Цикл `until` используется для выполнения заданного набора команд до тех пор, пока данное условие оценивается как ложное.
### Обобщенный синтаксис while

```bash
until condition
do
    ...
done
```
---
### Отличия между while и until
```bash
#!/bin/bash

count=0
while [ $count -le 10 ]
do
    echo "$(( count++ ))"
done

count=0
until [ $count -gt 10 ]
do
    echo "$(( count++ ))"
done
```
---
## Команды управления циклом
```bash
#!/bin/bash

count=0
while true
do
    if [ $count -eq 4 ]
    then
        (( count++ ))
        continue
    fi
    echo "$(( count++ ))"
    if [ $count -gt 10 ]
    then
        break
    fi
done
```
* `break` - завершает цикл
* `continue` - запускает следующую итерацию цикла

