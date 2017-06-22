Welcome to the BFDH wiki!

**Теоретические сведения**

Имеется распределенная вычислительная система, укомплектованная 𝑛 элементарными машинами. Задан набор из 𝑚 параллельных задач (task, job). Каждая задача 𝑗 ∈ 𝐽 = {1,2,...,𝑚} характеризуется временем 𝑡𝑗 решения и количеством 𝑟𝑗 элементарных машин, необходимых для нее. 
Требуется построить расписание (schedule) 𝑆 решения параллельных задач на распределенной ВС. Для каждой задачи необходимо определить момент времени 𝜏𝑗 ∈ R начала решения ее ветвей и их распределение по элементарным машинам. 
Один из подходов к приближенному решению задачи основан на ее сведении к задаче двумерной упаковки прямоугольников в полуограничен- ную полосу (2D strip packing, 2DSP). Каждая параллельная программа 𝑗 ∈ 𝐽 представляется в виде прямоугольника шириной 𝑟𝑗 и высотой 𝑡𝑗 условных единиц. Ширина полосы составляет 𝑛 условных единиц, высо- та – не ограничена. Требуется упаковать прямоугольники в полосу без их вращений и пересечений так, чтобы высота упаковки была минимальной. 

**Решение задачи**

Хранение данных (id задачи, количество требуемых вычислительных  машин, требуемое время) реализовать на основе хэш-таблицы, ключ - количество требуемых вычислительных  машин.

![](https://github.com/tonybragin/BFDH/blob/master/Screen%20Shot%202017-05-02%20at%2014.42.54.png)

Пример хранения данных в хэш-таблице

`struct listnode {`
    `int mach;`
    `int time;`
    `int id;`
    `struct listnode *next;`
`};`
`struct listnode *hashtab[];`

Реализовать функцию поиска наилучшей задачи для вставки в расписание.

`struct listnode *lookup_insert(struct listnode **hashtab, int left_mach)`
`{`
    `struct listnode *node;`
    `for (; left_mach > 0; left_mach--) {`
        `node = hashtab_lookup(hashtab, left_mach);`
        `if (node != NULL) {`
            `return node;`
        `}`
    `}`
    `return NULL;`
`}`

Реализовать работу алгоритма двумерной упаковки прямоугольников.

`while (count > 0) {`
        `left_mach = hash_size;`
        `now_time += max_time;`
        `max_time = 0;`
        `now_mach = 0;`
        `int f = 0;`
        `while (f != 1) {`
            `node = lookup_insert(hashtab, left_mach);`
            `if (node != NULL) {`
                `count--;`
             	  `fprintf(schedule, "%d %d %d %d %d\n", node->id,now_time, now_time + node->time, now_mach, now_mach + 			  node->mach - 1);`
                `if (node->time > max_time) max_time = node->time;`
                `now_mach += node->mach;`
                `left_mach = hash_size - now_mach;`
                `hashtab_delete(hashtab, node->mach);`
            `}`
            `else f = 1;`
        `}`
    `}`

**Результат**

![](https://github.com/tonybragin/BFDH/blob/master/Screen%20Shot%202017-05-02%20at%2014.58.01.png)

Результат работы программы

![](https://github.com/tonybragin/BFDH/blob/master/Untitled.png)

Иллюстрация результата