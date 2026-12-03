# Триггеры

    ### NEW 

        1) Триггер на таблицу membership. Если кто-то пытается добавить абонемент с ценой больше 90_000, то триггер должен автоматически понизить до 90_000.


        CREATE FUNCTION membership_price_trigger()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
		BEGIN
            IF NEW.price > 90000 THEN
            NEW.price := 90000;
            END IF;

            RETURN NEW;
        END;
		$$;


        CREATE TRIGGER before_insert_memberhip
        BEFORE INSERT ON membership
        FOR EACH ROW
        EXECUTE FUNCTION membership_price_trigger();


![alt text](image.png)

![alt text](image-1.png)


        ### ПРОВЕРКА

        INSERT INTO membership (price, start_date, end_date, client_id)
        VALUES (98000, '2026-11-26', '2027-11-27', 21);

        SELECT * FROM membership
        WHERE client_id = 21 AND start_date = '2026-11-26';


![alt text](image-2.png)

![alt text](image-3.png)




        2) Триггер на таблицу visit. Если при добавлении записи поле attended не указано, то по умолчанию ставить false.


        CREATE FUNCTION visit_attended_default()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            IF NEW.attended IS NULL THEN
            NEW.attended := false;
            END IF;

            RETURN NEW;
        END;
        $$;


        CREATE TRIGGER before_insert_visit
        BEFORE INSERT ON visit
        FOR EACH ROW EXECUTE FUNCTION visit_attended_default();

    
![alt text](image-4.png)

![alt text](image-5.png)

        ### ПРОВЕРКА

        INSERT INTO visit (client_id, training_id)
        VALUES (21, 16);


        SELECT * FROM visit
        WHERE client_id = 21 AND training_id = 16;


![alt text](image-6.png)

![alt text](image-7.png)





    ## OLD

    1) Триггер на таблицу client. При попытке удалить клиента, у которога телефон начинается на '+7917', триггер должен выдать ошибку и отменить удаление.


        CREATE FUNCTION delete_from_client()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            IF OLD.phone LIKE '+7917%' THEN
            RAISE EXCEPTION 'нельзя удалить клиента с данным номером телефона';
            END IF;

            RETURN OLD;
        END;
        $$;


        CREATE TRIGGER trigger_delete_client
        BEFORE DELETE ON client
        FOR EACH ROW EXECUTE FUNCTION
        delete_from_client();

    
![alt text](image-8.png)

![alt text](image-9.png)


        ### ПРОВЕРКА

        DELETE FROM client 
        WHERE client_id = 4;


        SELECT * FROM client
        WHERE client_id = 4;

    
![alt text](image-10.png)

![alt text](image-11.png)




    2) Триггер на таблицу coach. После удаления тренера триггер должен вывести сообщение 'Удален тренер: имя_тренера'.


    CREATE FUNCTION delete_coach()
    RETURNS TRIGGER
    LANGUAGE plpgsql
    AS $$
    BEGIN
        RAISE NOTICE 'Удален тренер: %', OLD.full_name;

        RETURN OLD;
    END;
    $$;


    CREATE TRIGGER trigger_delete_coach
    AFTER DELETE ON coach
    FOR EACH ROW EXECUTE FUNCTION
    delete_coach();


![alt text](image-12.png)

![alt text](image-13.png)


        ### ПРОВЕРКА

        DELETE FROM coach
        WHERE coach_id = 14;


![alt text](image-14.png)





    ## BEFORE

    1) Триггер на таблицу room. При добавлении зала, если название зала пустое или состоит из пробелов, то выбросить ошибку.


    CREATE FUNCTION insert_into_room()
    RETURNS TRIGGER
    LANGUAGE plpgsql
    AS $$
    BEGIN
        IF TRIM(NEW.room_name) = '' THEN
            RAISE EXCEPTION 'название зала не может быть пустым или состоять только из пробелов';
        END IF;

        RETURN NEW;
    END;
    $$;


    CREATE TRIGGER trigger_insert_into_room
    BEFORE INSERT ON room
    FOR EACH ROW EXECUTE FUNCTION
    insert_into_room();


![alt text](image-15.png)

![alt text](image-16.png)


        ### ПРОВЕРКА

        INSERT INTO room (room_name, capacity)
        VALUES('  ', 13);


![alt text](image-17.png)




        2) Триггер на таблицу training. Если длительность тренировки меньше 30 мин, то триггер должен автоматически изменить ее на 30 мин.


        CREATE FUNCTION training_min_duration()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            IF NEW.duration < 30 THEN
                NEW.duration := 30;
            END IF;

            RETURN NEW;
        END;
        $$;


        CREATE TRIGGER trigger_training_min_duration
        BEFORE INSERT ON training
        FOR EACH ROW EXECUTE FUNCTION training_min_duration();


![alt text](image-18.png)

![alt text](image-19.png)


        ### ПРОВЕРКА

        INSERT INTO training (training_name, duration, datetime, room_id, coach_id)
        VALUES ('Серфинг', 10, '2026-11-26 19:00', 1, 1);

        SELECT * FROM training
        WHERE training_id = 27;


![alt text](image-20.png)

![alt text](image-21.png)





    ## AFTER

        1) Триггер на таблицу client. После добавления клиента триггер должен вывести сообщение 'Успешно добавлен клиент () с телефоном ()'.


        CREATE FUNCTION insert_client_with_phone()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            RAISE NOTICE 'Успешно добавлен клиент % с телефоном %', NEW.full_name, NEW.phone;

            RETURN NEW;
        END;
        $$;


        CREATE TRIGGER trigger_insert_client_with_phone
        AFTER INSERT ON client
        FOR EACH ROW EXECUTE FUNCTION insert_client_with_phone();


![alt text](image-22.png)

![alt text](image-23.png)


        ### ПРОВЕРКА

        INSERT INTO client (full_name, phone)
        VALUES ('Золоторева Любовь Афанасьевна', '+7908999999');


![alt text](image-24.png)




        2) Триггер на таблицу membership. Если цена изменилась, трггер должен вывести 'Цена абонемента изменена. Было: (), Стало: ()'.


        CREATE FUNCTION update_membership_price()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            RAISE NOTICE 'Цена абонемента изменена. Было: %, Стало: %', OLD.price, NEW.price;

            RETURN NEW;
        END;
        $$;


        CREATE TRIGGER trigger_update_membership_price
        AFTER UPDATE ON membership
        FOR EACH ROW EXECUTE FUNCTION update_membership_price();


![alt text](image-26.png)

![alt text](image-27.png)


        ### ПРОВЕРКА

        SELECT * FROM membership
        WHERE membership_id = 23;


        UPDATE membership SET price = 60000
        WHERE membership_id = 23;


        SELECT * FROM membership
        WHERE membership_id = 23;


![alt text](image-25.png)

![alt text](image-28.png)

![alt text](image-29.png)





    ## ROW LEVEL

        1) Триггер на тадлицу room. Если изменилась вместимовть зала, то триггер должен обновить длительсность тренировок, проходящих в этом зале (вместимость больше - длительность тренировки дольше, и наоборот).
        

        CREATE FUNCTION update_room_capacity_and_duration()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            IF NEW.capacity <> OLD.capacity THEN
                UPDATE training SET duration = duration + 5 WHERE room_id = NEW.room_id;

                RAISE NOTICE 'Вместимость зала "%" изменилась. Длительность тренировок в нем увеличена на 5 минут.', NEW.room_name;
            END IF;

            RETURN NEW;
        END;
        $$;


        CREATE TRIGGER trigger_update_room_capacity_and_duration
        AFTER UPDATE ON room
        FOR EACH ROW EXECUTE FUNCTION
        update_room_capacity_and_duration();


![alt text](image-35.png)

![alt text](image-36.png)


        ### ПРОВЕРКА

        SELECT * FROM training
        WHERE room_id = 2;

        UPDATE room SET capacity = 40
        WHERE room_id = 2;


        SELECT * FROM training
        WHERE room_id = 2;

    
![alt text](image-37.png)

![alt text](image-38.png)

![alt text](image-39.png)


        2) Триггер на таблицу membership. Если обновили цену абонемента, то триггер должен автоматически продлить end_date yf 1 день.


        CREATE FUNCTION update_membership_price_with_end_date()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            IF NEW.price <> OLD.price THEN 
                NEW.end_date := OLD.end_date + INTERVAL '1 day';
            END IF;

            RETURN NEW;
        END;
        $$;


        CREATE TRIGGER trigger_update_membership_price_with_end_date
        BEFORE UPDATE ON membership
        FOR EACH ROW EXECUTE FUNCTION update_membership_price_with_end_date();


![alt text](image-30.png)

![alt text](image-31.png)


        ### ПРОВЕРКА

        SELECT * FROM membership
        WHERE membership_id = 23;

        UPDATE membership SET price = 80000
        WHERE membership_id = 23;

        SELECT * FROM membership
        WHERE membership_id = 23;


![alt text](image-32.png)

![alt text](image-33.png)

![alt text](image-34.png)





    ## STATEMENT LEVEL

        1) Триггер на таблицу training. Должен при удалении тренировки вывести 'Внимание! Из расписания были удалены тренировки (возможно, массово).'.


        CREATE FUNCTION statement_delete_training()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            RAISE NOTICE 'Внимание! Из расписания были удалены тренировки (возможно, массово).';

            RETURN NULL;
        END;
        $$;


        CREATE TRIGGER trigger_statement_delete_training
        AFTER DELETE ON training
        FOR EACH STATEMENT
        EXECUTE FUNCTION statement_delete_training();


![alt text](image-40.png)

![alt text](image-41.png)


        ### ПРОВЕРКА

        DELETE FROM training WHERE training_id IN (27, 26, 25);

![alt text](image-42.png)





        2) Триггер на таблицу coach. Перед вставкой в таблицу, триггер должен вывести 'Запущен процесс добавления тренеров'.


        CREATE FUNCTION statement_insert_coach()
        RETURNS TRIGGER
        LANGUAGE plpgsql
        AS $$
        BEGIN
            RAISE NOTICE 'Запущен процесс добавления тренеров';
            
            RETURN NULL;
        END;
        $$; 


        CREATE TRIGGER trigger_statement_insert_coach
        BEFORE INSERT ON coach
        FOR EACH STATEMENT EXECUTE FUNCTION statement_insert_coach();

    
![alt text](image-43.png)

![alt text](image-44.png)


        ### ПРОВЕРКА

        INSERT INTO coach (full_name, specialization, age)
        VALUES ('Литвинова Елена Владимировна', 'Йога', 30),
        ('Нарочинская Марина Владимировна', 'Бокс', 35);


![alt text](image-45.png)



    ## Отображение всех триггеров

        SELECT event_object_table AS table_name, trigger_name
        FROM information_schema.triggers;

![alt text](image-46.png)





# Кроны

    1) Задача, которая каждую минуту будет записывать в лог-таблицу информацию о количестве клиентов в базе.


    CREATE TABLE cron_logs (
        log_id SERIAL PRIMARY KEY,
        log_time TIMESTAMP DEFAULT NOW(),
        message TEXT
    );


    SELECT cron.schedule(
        'daily_client_count',
        '0 0 * * *',
        $$
            INSERT INTO cron_logs (message)
            SELECT 'Всего клиентов в базе: ' || COUNT(*) FROM client;
        $$
    );


![alt text](image-47.png)




    2) Очистка просроченных абонементов. Каждое воскресенье в 3 часа ночи удалять все абонементы, у которых срок действия истек.


        SELECT cron.schedule(
            'weekly_membership_cleanup',
            '0 3 * * 0',
            $$
                DELETE FROM memberhsip
                WHERE end_date < CURRENT_DATE;
            $$
        );


![alt text](image-48.png)




    3) Проверка статуса. Каждые 30 минут записывать в лог сообщение о том, что система работает штатно.


        SELECT cron.schedule(
            'system_status_check',
            '*/30 * * * *',
            $$
                INSERT INTO cron_logs (message)
                VALUES ('Система работает штатно.');
            $$
        );


![alt text](image-49.png)



    ### Запрос на просмотр всех кронов

        SELECT jobid, schedule, command, active
        FROM cron.job;


![alt text](image-50.png)


![alt text](image-51.png)