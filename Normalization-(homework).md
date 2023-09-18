```
DROP TABLE IF EXISTS trips;

CREATE table trips(client text, nationality text, country text, city text, started_at date, finished_at date, price integer, hotel text, hotels_stars decimal, with_insurance boolean, insurer text);

insert into trips(client, nationality, country, city, started_at, finished_at, price, hotel, hotels_stars, with_insurance, insurer)
values
  ('Буланов Вадим Викторович',  'Россия', 'Вьетнам',  'Фантхьет', '2021-04-14', '2021-04-28', 200000, 'Rubens Boutique Hotel',  4.5,  true, 'Совкомбанк Страхование'),
  ('Иванов Андрей Сергеевич', 'Казахстан', 'Египет', 'Шарм-эль-Щейх', '2021-05-13', '2021-05-27', 140000, 'Hilton Sharks Bay', 4, true, 'РЕСО-Гарантия'),
  ('Иванов Андрей Сергеевич', 'Россия', 'Тайланд', 'Самуи', '2021-04-12', '2021-04-26', 250000, 'Silavadee Resort', 4.5, true,  'АльфаСтрахование'),
  ('Федорова Анна Владимировна', 'Россия', 'Тунис', 'Джерба', '2022-06-05', '2022-06-19', 120000, 'Hotel Djerba Resort', 4, false, NULL),
  ('Логинов Андрей Викторович', 'Россия', 'Вьетнам', 'Фантхьет', '2023-03-23', '2023-04-07', 140000, 'Rubens Boutique Hotel', 5,  false, NULL)
```

выполнение данного кода создаст в вашей БД таблицу trips и заполнит ее данными. Вам необходимо:
1. нормализовать эту таблицу до рабочего состояния (как бы это сделали вы). Можно с пояснениями почему именно так, а не иначе
2. нормализовать эту таблицу до 6 НФ

результат желательно прислать в таком же виде: код, который я смогу выполнить в своей БД и увидеть результат