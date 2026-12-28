# Отчёт о настройке и проверке мониторинга `zabbix-agent-1`

## 1. Общие сведения
* **Узел:** `zabbix-agent-1` (`192.168.56.11:10050`)
* **Сервер Zabbix:** `zabbix-server` (`192.168.56.10:10051`)
* **ОС:** Debian 11 (Bullseye)
* **Версия агента:** Zabbix Agent 6.0.49
* **Шаблон:** `Linux by Zabbix agent` (пассивный опрос)
* **Итоговый статус:** `Активировано`, доступность **ZBX** — зелёная (без шифрования, ошибок в столбце **Инфо** нет)[cite: 1]

## 2. Конфигурация агента
В `/etc/zabbix/zabbix_agentd.conf` оставлены без дублей ключевые параметры:

```ini
Server=192.168.56.10
ServerActive=192.168.56.10
Hostname=zabbix-agent-1
## 5. Скриншоты и артефакты
* ![Скриншот Zabbix 1](img/zabbix-agent-1/image_d466b7.png)
* ![Скриншот Zabbix 2](img/zabbix-agent-1/image_d466d9.png)
* ![Скриншот Zabbix 3](img/zabbix-agent-1/image_d46a75.png)
