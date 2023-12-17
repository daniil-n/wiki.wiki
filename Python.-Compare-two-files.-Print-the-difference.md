**file1.txt**
```text
one
two 
three
```

**file2.txt**
```text
one
two 
```

**main.py**
```python
with open("file1.txt") as file1, open("file2.txt") as file2:
    array_one, array_two = [row.strip() for row in file1], [row.strip() for row in file2]

diff = list(set(array_one) ^ set(array_two)) # XOR
diff.sort()
for i in diff:
    print(i)
```

***

output:
```text
three
```