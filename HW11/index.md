# Результаты выполнения запросов до добавления индексов

    1) EXPLAIN (ANALYZE, BUFFERS) 
    SELECT * FROM membership WHERE price > 45000;

![alt text](image.png)



    2) EXPLAIN (ANALYZE, BUFFERS)
    SELECT * FROM client WHERE phone = '+79150000001';

![alt text](image-1.png)



    3) EXPLAIN (ANALYZE, BUFFERS) 
    SELECT * FROM client WHERE full_name LIKE '%№999';

![alt text](image-2.png)

    

    4) EXPLAIN (ANALYZE, BUFFERS) 
    SELECT * FROM client WHERE full_name LIKE 'Клиент №299%';

![alt text](image-3.png)





# Результаты выполнения запросов после добавления индексов

    1) EXPLAIN (ANALYZE, BUFFERS) 
    SELECT * FROM membership WHERE price > 45000;

![alt text](image-4.png)



    2) EXPLAIN (ANALYZE, BUFFERS)
    SELECT * FROM client WHERE phone = '+79150000001';

![alt text](image-5.png)



    3) EXPLAIN (ANALYZE, BUFFERS) 
    SELECT * FROM client WHERE full_name LIKE '%№999';

![alt text](image-6.png)



     4) EXPLAIN (ANALYZE, BUFFERS) 
    SELECT * FROM client WHERE full_name LIKE 'Клиент №299%';

![alt text](image-7.png)





# Добавление индексов

    1) Индекс на таблицу абонементов и строку стоимости B-TREE, тк нужно проверять промежуток

        CREATE INDEX idx_membership_price ON membership(price);


    2) Индекс на таблиу клиентов и строку номера телефона HASH, тк нужно проверять точное совпадение 
        
        CREATE INDEX idx_client_phone ON client USING HASH (phone);


    3) Индекс на таблицу клиентов и строку имени B-TREE, тк нужно проверять LIKE 

        CREATE INDEX idx_client_full_name ON client(full_name);


    4) И обновляем статистику

        ANALYZE membership;
        ANALYZE client;



# Анализ выполнения запросов

1) Запрос на `>`

    * Без индекса: Использован Seq Scan. Время: 27.234 мc. Buffers: 1911

    * С индексом B-tree: Использован Bitmap Heap Scan и Bitmap Index Scan. Время: 18.112 мс (стало примерно в 1.5 раза быстрее). Buffers: 1911 (количество прочитанных страниц осталось тем же)

    * Вывод: B-tree отлично оптимизирует поиск по диапазону.

    Здесь нам подошло не так много данных под диапазон, поэтому усорение не настолько значительное, но если бы данных было больше, то ускорение было бы заметнее.



2) Запрос на `=`

    * Без индекса: Использован Seq Scan. Время: 115.555 мc. Buffers: 2501

    * С индексом Hash: Использован Index Scan. Время: 0.084 мс. Buffers: 3

    * Вывод: Hash отлично оптимизирует поиск по определенному значению.

    Hash-индекс оказался высокопроизводительным для точного поиска. Время выполнения сократилось в тысячи раз, и количество прочитанных страниц изменилось с 2501 до 3.



3) Зпрос на `LIKE '%abc'`

    * Без индекса: Использован Seq Scan. Время: 103.704 мc. Buffers: 2501

    * С индексом B-tree: Использован Seq Scan. Время: 107.297 мс. Buffers: 2501

    * Вывод: Никакой оптимизации не произошло, тк данные отсортированы по индексу, но эта сортировка в запросе не используется, тк ищем не по началу слова.



4) Зпрос на `LIKE 'abc%'`

    * Без индекса: Использован Seq Scan. Время: 128.676 мc. Buffers: 2501

    * С индексом B-tree: Использован  Seq Scan. Время: 124.728 мс. Buffers: 2501

    * Вывод: Хоть B-tree индекс может использоваться для поиска по префиксу (LIKE 'abc%'), здесь планировщик решил, что проще прочитать всю таблицу, тк под условие подходит 1111 строк. Для того чтобы индекс сработал, префикс должен быть более уникальным, находить меньшее количество сторк.