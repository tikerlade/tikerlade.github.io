---
title:          "🕒 Сегодня я наконец-то разобрался с time.time"
description:    "Почему time.time() может соврать про длительность и что использовать вместо него"
date:           2026-05-25T12:00:00+03:00
draft:          true
---
Недавно увидел замер времени в Python через `time.time()`. Я много раз слышал, что это плохая практика, и что правильнее использовать `time.perf_counter()` — но не знал почему. Пошел разбираться (или, кажется, стало пора прочитать [документацию](https://docs.python.org/3/library/time.html#time.time)...). Вот сэмпл кода:

```python
@app.post("/extract_tags")
async def extract_tags_endpoint(request: TextRequest):
    start_time = time.time()
    tags = extract_tags_simple(request.text)
    processing_time = time.time() - start_time

    return TagResponse(
        tags=tags,
        count=len(tags),
        processing_time=round(processing_time, 3)
    )
```

## Что такое `time.time()`
`time.time()` по сути это wall time (дословно — настенные часы) нашего компа. Типа "сколько сейчас времени?". Эта функция возвращает количество секунд с 1 января 1970 года (Unix epoch). И оказывается, что разница двух вызовов может вернуть отрицательный временной интервал. В [документации](https://docs.python.org/3/library/time.html#time.time) эта функция довольно подробно описана.

## Что такое NTP и зачем он трогает часы
Время на компьютере замеряется так же как и в наручных часах - через кварцевый генератор. И он со временем накапливает ошибку — обычно несколько секунд в сутки. Для синхронизации есть NTP-демон (`chrony`, `systemd-timesyncd`, `ntpd`). Он периодически:
1. Спрашивает эталонный сервер: «сколько у тебя сейчас?»
2. Сравнивает со своими часами
3. Корректирует — двумя способами:
    - **Slew**: плавно ускоряет или замедляет ход часов, чтобы догнать за минуты
    - **Step**: резко сдвигает часы на нужную величину. Применяется, если разница превысила порог (по умолчанию 128 мс в `ntpd`)

Именно **step** ломает `time.time()`. Если NTP решил «у тебя часы спешат на 200 мс, ставлю их назад» — следующий `time.time()` вернет значение **меньше предыдущего**.

В NTP-сервер (Network Time Protocol) можно руками сделать запрос:

```bash
sntp time.apple.com
>>> +0.011577 +/- 0.023279 time.apple.com 17.253.38.35
```

Можно попробовать воспроизвести багу. В одном терминале запусти детектор прыжков:
```python
import time

prev = time.time()
while True:
    now = time.time()
    delta = now - prev
    if abs(delta) > 0.5:
        print(f"JUMP: delta = {delta:+.3f}s at {now:.3f}")
    prev = now
    time.sleep(0.1)
```

В другом терминале — принудительная NTP-коррекция (на macOS):

```bash
sudo sntp -sS time.apple.com
```

Флаги: `-s` set the system clock, `-S` step the time (резкая коррекция). В первом терминале будет что-то вроде:

```
JUMP: delta = -0.012s at 1748019432.123
```

## Что использовать вместо `time.time()`
`time.perf_counter()` — это другой системный вызов: `clock_gettime(CLOCK_MONOTONIC)`. Монотонные часы и они дают некоторые гарантии:
- **Никогда не идут назад**
- Не зависят от NTP step-коррекций (slew влияет, но в пределах долей процента)
- Не зависят от DST, timezone, ручного изменения часов

```python
import time

start = time.perf_counter()
tags = extract_tags_simple(request.text)
processing_time = time.perf_counter() - start
```

То, что это разные типы "часов" можно подсмотреть если запросить характеристики из стандартной библиотеки:

```python
>>> import time
>>> time.get_clock_info('time')
namespace(adjustable=True,  implementation='clock_gettime(CLOCK_REALTIME)',  monotonic=False, resolution=1e-09)
>>> time.get_clock_info('perf_counter')
namespace(adjustable=False, implementation='clock_gettime(CLOCK_MONOTONIC)', monotonic=True,  resolution=1e-09)
```

Посмотрев на выводы можно найти два дифа:
- `monotonic=False/True` - монотонны ли значения часов
- `adjustable=True/False` - может ли NTP корректировать значение часов

И если вдруг вы решили померять что-то дольше 2^53нс (LOL, это 104 дня) и не хотите ничего потерять из-за случайных округлений можно использовать `time.perf_counter_ns()`. Он возвращает значение как `int`, а не `float`, и сохранит вам точность представления.

## Некоторый пример с `perf_counter`
В Jupyter Notebook'ах есть такая magic комманда `%%timeit`. Меряет время исполнения ячейки. Так вот, я посмотрел как она реализована. По сути это обертка над пакетом стандартной библиотеки `timeit`, которая уже вызывает `time.perf_counter()` - [GitHub](https://github.com/python/cpython/blob/main/Lib/timeit.py#L30):
```python
# Lib/timeit.py:
default_timer = time.perf_counter
```

## Когда `time.time()` все-таки правильный выбор

`time.perf_counter()` — это счетчик, его абсолютное значение не имеет смысла (точка отсчета произвольная, на разных машинах разная). Поэтому он годится только для интервалов. `time.time()` все еще полезная штука - вы же смотрите на часы на стене дома. Нужен он там, где речь о моменте, а не о длительности:
- Логирование «когда событие произошло» — для отметки `2026-05-22T14:33:21Z`
- `created_at`/`updated_at` в БД
- TTL для кэшей с фиксированным сроком
- Подпись JWT с `exp`/`iat` полями

Везде, где результат показывается человеку и имеет смысл в абсолютном течение времени (или передается между системами) — wall clock. Везде, где происходит замер продолжительности — monotonic.

## Nitpick
Это конечно придирка, но все же. Округление — это задача клиента (графана округлит для отображения, лог сам решит сколько знаков показать). API должно возвращать сырое значение. Иначе тут можно получить "оптимизацию" (0.0004 → 0.000).

```python
processing_time=round(processing_time, 3)
```
