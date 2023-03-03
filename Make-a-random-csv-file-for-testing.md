Here is a script to make a random csv file for testing various scripts

```python
import random

# Generate random time and data
time = [i for i in range(0, 601, 10)]
data = [random.randint(0, 100) for i in range(len(time))]

# Write to file
with open('example_input.csv', 'w') as f:
    for t, d in zip(time, data):
        f.write(f'{t},{d}\n')
```