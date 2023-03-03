# Make a prompt asking a yes or no question.
If the answer is yes, the variable becomes "1" else it becomes "0"
```python
answer = input("Answer this question? y/n ")
# If the answer was y, gives the "answer" variable the value 1, otherwise give it 0
if answer == "y": answer = 1
else: answer = 0
print(answer)
```

# Make a prompt asking to name a specific variable
```python
some_variable = input("Name this variable: ")
```