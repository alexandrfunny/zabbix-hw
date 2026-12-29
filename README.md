# Отчёт о настройке и проверке мониторинга `zabbix-agent-1`

**Студент:** Доронин Александр  
**Дисциплина / задача:** Мониторинг инфраструктуры с помощью Zabbix  
**Дата проверки:** 28.12.2026  

---

## 1. Общие сведения
* **Узел:** `zabbix-agent-1` (`192.168.56.11:10050`)
* **Сервер Zabbix:** `zabbix-server` (`192.168.56.10:10051`)
* **ОС:** Debian 11 (Bullseye)
* **Версия агента:** Zabbix Agent 6.0.49
* **Шаблон:** `Linux by Zabbix agent` (пассивный опрос)
* **Итоговый статус:** `Активировано`, доступность **ZBX** — зелёная (без шифрования, ошибок в столбце **Инфо** нет)

## 2. Конфигурация агента
В `/etc/zabbix/zabbix_agentd.conf` оставлены без дублей ключевые параметры:

```ini
Server=192.168.56.10
ServerActive=192.168.56.10
Hostname=zabbix-agent-1

## 5. Скриншоты и артефакты
Файлы размещены в каталоге `img/zabbix-agent-1/`:

* ![Скриншот Zabbix — данные узла 1](https://raw.githubusercontent.com/alexandrfunny/zabbix-hw/main/img/zabbix-agent-1/image_d466b7.png)
* ![Скриншот Zabbix — данные узла 2](https://raw.githubusercontent.com/alexandrfunny/zabbix-hw/main/img/zabbix-agent-1/image_d466d9.png)
* ![Скриншот Zabbix — данные узла 3](https://raw.githubusercontent.com/alexandrfunny/zabbix-hw/main/img/zabbix-agent-1/image_d46a75.png)
