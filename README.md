
# Решения задач

1. 70 Climbing Stairs  

https://leetcode.com/problems/climbing-stairs/description/?envType=problem-list-v2&envId=dynamic-programming

[решение](./climbing_stairs/readme.md)

2. 45 Jump game 2

https://leetcode.com/problems/jump-game-ii/?envType=problem-list-v2&envId=dynamic-programming

[решение](./jump_game_2/readme.md)

3. 119 Pascal's Triangle II

https://leetcode.com/problems/pascals-triangle-ii/description/?envType=problem-list-v2&envId=dynamic-programming

[решение](./pascal_triangle_2/readme.md)

4. 121 Best Time to Buy and Sell Stock 1

https://leetcode.com/problems/best-time-to-buy-and-sell-stock/description/?envType=problem-list-v2&envId=dynamic-programming

[решение](./best_time_1/readme.md)

5. 122 Best Time to Buy and Sell Stock II

https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/?envType=problem-list-v2&envId=dynamic-programming

[решение](./best_time_2/readme.md)

# Ответы на вопросы: 

1. Что такое динамическое программирование

Метод оптимизации алгоритмов когда одну задачу делим на много маленьких  
оптимизируем решение, делая все один раз с минимально возможными затратами  
отличием является сохранение результатов и их переиспользования  

2. Что такое Big O()

Математическая запись, описывающая зависимость роста затрат при росте входных данных в алгоритмах  
Затраты могут быть по времени или памяти.  
Позволяет оценивать алгоритмы без привязки к языку, процессору и тд  

Ex. один for от 1 до n имеет затраты O(n)

3. Что такое мемоизация в рекурсии

Метод оптимизации рекурсивных алгоритмов, подразумевающих сохранение результатов функции  
и последующую выдачу результата из сохраненных данных  

Вызвали функцию один раз, посчитали, сохранили в словарик  
при повторном вызове с теми же параметрами - ничего не считаем, а просто ходим в словарик и выводим ответ оттуда
