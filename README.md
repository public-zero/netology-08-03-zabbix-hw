# Домашнее задание к занятию "08-03. Система мониторинга Zabbix. Часть 2" - VO

## Задание 1

Создан собственный шаблон Zabbix с названием **Задание 1**.

В шаблоне созданы два элемента данных:

```
CPU usage percent
RAM usage percent
```

Параметры элемента данных для CPU:

```
Name: CPU usage percent
Type: Calculated
Key: task01.cpu.usage.percent
Formula: last(//system.cpu.util[,user])
Type of information: Numeric (float)
Units: %
Update interval: 30s
```

Поскольку шаблон Linux by Zabbix agent уже содержит Item “system.cpu.util” то такой же Item нельзя использовать в своем
кастомном шаблоне и одновременно привязать эти два шаблона к одному хосту. Поэтому для шаблона «Задание 2» используем 
тип “Calculated” с формулой, а не тип “Zabbix agent”. 

Параметры элемента данных для RAM:

```
Name: RAM usage percent
Type: Zabbix agent
Key: vm.memory.size[pused]
Type of information: Numeric (float)
Units: %
Update interval: 30s
```

Скриншот страницы шаблона с названием **Задание 1**:

![Задание 1](img/task1_template_items.png)

---

## Задание 2

В Zabbix добавлены два хоста:

```
Host 01 Zabbix server VO
Host 02 Ubuntu 24.04 VO
```

На оба хоста установлен и настроен Zabbix Agent.

Zabbix Server добавлен в список разрешённых серверов для агентов:

```
Server=10.1.0.1
ServerActive=10.1.0.1
```

К обоим хостам привязан шаблон:

```
Linux by Zabbix agent
```

Результат задания 2 показан вместе с заданием 3.

---

## Задание 3

К двум хостам привязан созданный шаблон:

```
Задание 1
```

Также к обоим хостам привязан шаблон:

```
Linux by Zabbix agent
```

На странице хостов можно видеть привязанные шаблоны и статус:

```
Host 01 Zabbix server VO
Templates: Linux by Zabbix agent, Zabbix server health, Задание 1
Status: ZBX green

Host 02 Ubuntu 24.04 VO
Templates: Linux by Zabbix agent, Задание 1
Status: ZBX green
```

Скриншот страницы хостов с привязанными шаблонами и зелёным статусом подключения:

![Задание 2-3](img/task2-3_templates_hosts.png)

В разделе **Monitoring → Latest data** проверил, что данные из шаблона **Задание 1** поступают по обоим хостам:

```
CPU usage percent
RAM usage percent
```

---

## Задание 4

Создан кастомный дашборд с названием **Задание 4**.

На дашборд добавлены графики:

```
CPU usage percent Host 01
CPU usage percent Host 02
RAM usage percent Host 01
RAM usage percent Host 02
```

Скриншот дашборда с названием **Задание 4**:

![Задание 4](img/task4_dashboard.png)
