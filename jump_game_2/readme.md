# Ответ:

```python
class Solution:
    def jump(self, nums: list[int]) -> int:
        n = len(nums)
        if n < 2:
            return 0
        ans = 0
        end = 0
        daleko = 0
        for i in range(n - 1):
            daleko = max(daleko, i + nums[i])
            if i != end:
                continue
            ans += 1
            end = daleko
            if end >= n - 1:
                break
        return ans
```

# Почему

идем по массиву, находим максимально дальнее число, на которое можем пойти.  
всегда его обновляем  
если числа больше не нашлось, то мы добавляем новый ход   
если end >= n-1, то мы дошли до конца

Поэтому память: O(1)  
Время: O(n) - тк for по всем элементам  


![img_3.png](img_3.png)
