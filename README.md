# Домашнее задание: Система мониторинга Zabbix

**Студент:** Доронин Александр  
**Репозиторий:** `zabbix-hw` (ветка `main`)  
**Дата проверки:** 28.12.2026

---

## Задание 1. Установка Zabbix Server и веб-интерфейса

### Использованные команды
```bash
sudo apt install postgresql
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4%2Bdebian11_all.deb
dpkg -i zabbix-release_6.0-4+debian11_all.deb
apt update
sudo apt install zabbix-server-pgsql zabbix-frontend-php php7.4-pgsql zabbix-apache-conf zabbix-sql-scripts nano -y
su - postgres -c 'psql --command "CREATE USER zabbix WITH PASSWORD '\''123456789'\'';"'
su - postgres -c 'psql --command "CREATE DATABASE zabbix OWNER zabbix;"'
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
sed -i 's/# DBPassword=/DBPassword=123456789/g' /etc/zabbix/zabbix_server.conf
sudo systemctl restart zabbix-server apache2
sudo systemctl enable zabbix-server apache2
```

### Скриншоты
> Примечание: по эталону здесь ожидается скриншот авторизации/дашборда веб-интерфейса Zabbix. При наличии добавьте его в `img/zabbix-agent-1/` и замените ссылку ниже.

![Веб-интерфейс / дашборд Zabbix (требуется заменить на скриншот входа/дашборда)](img/zabbix-agent-1/image_d466b7.png)

---

## Задание 2. Установка и проверка Zabbix Agent

### Конфигурация (`/etc/zabbix/zabbix_agentd.conf`)
```ini
Server=192.168.56.10
ServerActive=192.168.56.10
Hostname=zabbix-agent-1
```

Резервная копия перед очисткой дублей: `/etc/zabbix/zabbix_agentd.conf.bak`.

### Использованные команды
```bash
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4%2Bdebian11_all.deb
dpkg -i zabbix-release_6.0-4+debian11_all.deb
apt update
sudo apt install zabbix-agent -y
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
```

### Скриншоты
* **Список узлов (`Configuration > Hosts` / `Узлы сети`):** *догрузить скриншот со статусом `ZBX` (по эталону — для обоих хостов).*
* **Лог агента (`zabbix_agentd.log`):** *догрузить скриншот работы агента с сервером.*
* **Последние данные (`Monitoring > Latest data`):**

![Monitoring -> Latest data (фильтр по узлу)](img/zabbix-agent-1/image_d466d9.png)

![Monitoring -> Latest data (сводка метрик)](img/zabbix-agent-1/image_d46a75.png)

---

## Задание 3* (опционально). Zabbix Agent на Windows
*Скриншот `Latest data` со свободным местом на диске `C:` не прикладывался.*
