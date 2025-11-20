# Ответ:

```python
class Solution:
    def getRow(self, rowIndex: int) -> List[int]:
        if rowIndex == 0:
            return [1]

        answer = [[1]]

        for i in range(rowIndex):
            c = [0] + answer[-1] + [0]
            d = []
            for j in range(1, len(c)):
                d.append(c[j - 1] + c[j])
            answer.append(d)
        
        return answer[-1]
```

# Почему

втупую считаем треугольник в лоб


Память: O(n) - тк храним массив n длиной  
Время: O(n^2) - тк второй вложенный for  

![img.png](img.png)