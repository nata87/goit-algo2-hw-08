# Домашнє завдання до теми Алгоритми контролю потоку та обмеження швидкості

## Завдання

Реалізовано два механізми **Rate Limiting** для чат-системи:

1. **Sliding Window Rate Limiter**  
   Обмежує кількість повідомлень у фіксованому часовому вікні (`window_size`)  
   з максимально допустимою кількістю повідомлень (`max_requests`)

2. **Throttling Rate Limiter**  
   Забезпечує фіксований інтервал (`min_interval`) між повідомленнями користувача

---

## Запуск
1. Клонуйте репозиторій git clone https://github.com/nata87/goit-algo2-hw-08
2. У терміналі виконайте:

```bash
python task1.py
```
---

```bash
python task1.py
```
--- 

## Результат 

### Завдання 1

![Results](result_task1.png)

### Завдання 2

![Results](result_task2.png)