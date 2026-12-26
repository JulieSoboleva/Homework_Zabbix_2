# Домашнее задание: Zabbix. Часть 2 - Соболева Юля

## Задание 1. Создание шаблона «Task_1»

Создан шаблон `Task_1` (группа `Templates`).

Добавлены Items:
- `CPU load, %` — ключ `system.cpu.util[,idle]`, preprocessing `return 100 - value;`
- `RAM load, %` — ключ `vm.memory.size[pavailable]`, preprocessing `return 100 - value;`
- `Agent availability` — ключ `agent.ping`

![Скриншот шаблона Task_1](/screenshorts/task_1.png)

---

## Задание 2 и 3. Добавление хостов и привязка шаблона

Установлен Zabbix Agent на две виртуальные машины. В конфигурации агентов указан IP Zabbix Server.

Добавлены хосты:
- `sobolevayum-1`
- `sobolevayum-2`

К обоим хостам привязан шаблон `Task_1`. Статус подключения — зелёный (ZBX).

![Скриншот хостов с привязкой шаблона](/screenshots/task_2_1.png)

![Latest data](/screenshots/task_2_2.png)

---

## Задание 4. Кастомный дашборд

Создан дашборд `Task_4` с двумя графиками:
- `CPU load, %` (оба хоста)
- `RAM load, %` (оба хоста)

![Скриншот дашборда Task_4](/screenshots/task_4.png)

## Задание 5*. Карта сети

Создана карта `Task_5` с хостами `sobolevayum-1` и `sobolevayum-2`, соединёнными линком. К линку привязан триггер `agent.ping` хоста `sobolevayum-1` с индикатором «красная сплошная линия».

При выключении хоста `sobolevayum-1` триггер сработал, линк стал красной сплошной линией.

![Скриншот карты Task_5](/screenshots/task_5_1.png)
![Скриншот карты Task_5 по триггеру](/screenshots/task_5_2.png)

---

## Задание 6*. UserParameter на bash

Код скрипта `/usr/local/bin/zabbix_custom.sh`:

```bash
#!/bin/bash
case "$1" in
    1) echo "Соболева Юлия Михайловна" ;;
    2) date "+%Y-%m-%d %H:%M:%S" ;;
    *) echo "Unknown"; exit 1 ;;
esac
```

UserParameter в `zabbix_agentd.conf`:

```text
UserParameter=custom.info[*],/usr/local/bin/zabbix_custom.sh $1
```
![Скриншот Task_6 Latest data](/screenshots/task_6.png)

---

## Задание 7*. UserParameter на Python

Код скрипта `/usr/local/bin/zabbix_custom.py`:

```python
#!/usr/bin/env python3
import sys, datetime

arg = sys.argv[1] if len(sys.argv) > 1 else ""
if arg == "1":
    print("Соболева Юлия Михайловна")
elif arg == "2":
    print(datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
elif arg == "-ping":
    print("pong")
elif arg == "-simple_print":
    print("simple print works")
else:
    print(f"Unknown: {arg}")
```

UserParameter:

```text
UserParameter=custom.python[*],/usr/local/bin/zabbix_custom.py $1
```
![Скриншот Task_7 Latest data](/screenshots/task_7.png)

---

## Задание 8*. Автообнаружение

Создано правило обнаружения `Discover Zabbix agents` (тип Zabbix agent, ключ `system.uname`). Создано действие, автоматически добавляющее обнаруженные хосты.

![Скриншот Discover rule](/screenshots/task_8_1.png)

![Скриншот Discover](/screenshots/task_8_2.png)
