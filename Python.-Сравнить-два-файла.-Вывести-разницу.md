```python
with open("file1.txt") as file:
    array_one = [row.strip() for row in file]

with open("file2.txt") as file:
    array_two = [row.strip() for row in file]


diff = list(set(array_one) ^ set(array_two)) # XOR
diff.sort()
for i in diff:
    print(i)
```