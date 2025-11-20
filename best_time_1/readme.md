# Ответ:

```python
class Solution(object):
    def maxProfit(self, prices):
        max_profit = 0
        min_kek = 99999999
        for i in prices:
            if i < min_kek:
                min_kek = i
                continue
            max_profit = max(max_profit, i - min_kek)

        return max_profit
```

# Почему

тк у нас одна сделка просто ищем разницу между минимумом и максимумом 


Память: O(1)  
Время: O(n) - тк один for  

![img.png](img.png)
