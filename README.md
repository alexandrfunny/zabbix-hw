# Домашнее задание: Система мониторинга Zabbix

**Студент:** Доронин Александр  
**Репозиторий:** `zabbix-hw`

---

## Задание 1. Установка Zabbix Server и веб-интерфейса

### Использованные команды
```bash
sudo apt install postgresql
wget https://repo.zabbix.com/zabbix/6.0/debian/pool/main/z/zabbix-release/zabbix-release_6.0-4%2Bdebian11_all.deb
dpkg -i zabbix-release_6.0-4+debian11_all.deb
apt update
sudo apt install zabbix-server-pgsql zabbix-frontend-php php7.4-pgsql zabbix-apache-conf zabbix-sql-scripts nano -y
sudo systemctl restart zabbix-server apache2
sudo systemctl enable zabbix-server apache2
```

### Скриншоты
* ![Веб-интерфейс / данные Zabbix](img/zabbix-agent-1/image_d466b7.png)

---

## Задание 2. Установка и проверка Zabbix Agent

### Конфигурация (`/etc/zabbix/zabbix_agentd.conf`)
```ini
Server=192.168.56.10
ServerActive=192.168.56.10
Hostname=zabbix-agent-1
```

### Использованные команды
```bash
sudo apt install zabbix-agent -y
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent
```

### Скриншоты
* ![Список узлов / состояние агента](img/zabbix-agent-1/image_d466d9.png)
* ![Monitoring -> Latest data](img/zabbix-agent-1/image_d46a75.png)

---

## Задание 3* (опционально). Zabbix Agent на Windows
*Скриншот `Latest data` со свободным местом на диске `C:` — при наличии догрузить в `img/` и добавить ссылку.*
