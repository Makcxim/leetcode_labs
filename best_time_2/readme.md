# Ответ:

```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        profit = 0
        for i in range(1, len(prices)):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit
```

# Почему

у нас бесконечность транзакций  
суммой максимального профита будет просто все транзакции,  
которые идут друг за другом с увеличением  
те мы не держим акцию больше 1 хода  
тк в локальном увеличение разница между минимум и максимум будет равна  
сумме разниц между каждым увеличением 

Память: O(1)  
Время: O(n) - тк один for  

![img.png](img.png)
