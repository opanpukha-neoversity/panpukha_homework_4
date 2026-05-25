# Домашнє завдання №4. Пакети, сервіси та журнали

ПІБ: Oleksii Panpukha
Файл: `panpukha_homework_4.md`

---

## Завдання 1. Менеджери пакетів

### 1. Оновлення списку пакетів

```bash
sudo apt update
```

### 2. Встановлення утиліти `tree`

```bash
sudo apt install -y tree
```

### 3. Перевірка, чи встановлено пакет, і виведення версії

```bash
dpkg -s tree | grep Status
tree --version
```

### 4. Видалення встановленого пакета

```bash
sudo apt remove -y tree
```

### 5. Перевірка після видалення

```bash
dpkg -s tree | grep Status || echo "Пакет tree видалено"
```

---

## Завдання 2. Керування сервісами через `systemctl`

Для цього завдання використовується сервіс `cron`.

### 1. Перевірка статусу сервісу `cron`

```bash
systemctl status cron --no-pager
```

### 2. Зупинка сервісу

```bash
sudo systemctl stop cron
```

### 3. Перевірка, що сервіс не активний

```bash
systemctl is-active cron
```

Очікуваний результат:

```bash
inactive
```

### 4. Запуск сервісу знову

```bash
sudo systemctl start cron
```

### 5. Перевірка, що сервіс активний

```bash
systemctl is-active cron
```

Очікуваний результат:

```bash
active
```

### 6. Додавання сервісу в автозавантаження

```bash
sudo systemctl enable cron
```

---

## Завдання 3. Робота з логами

### 1. Перехід у директорію `/var/log`

```bash
cd /var/log
```

### 2. Виведення останніх 10 рядків файлу `syslog`

```bash
sudo tail -n 10 syslog
```

Якщо файлу `syslog` немає, можна використати:

```bash
sudo tail -n 10 messages
```

### 3. Перегляд тільки помилок через `journalctl`

```bash
journalctl -p err -b --no-pager
```

### 4. Пошук записів про запуск або зупинку сервісу `cron`

```bash
journalctl -u cron --since "today" --no-pager
```

Або коротше, останні записи:

```bash
journalctl -u cron --since "1 hour ago" --no-pager | tail -n 20
```

---

## Завдання 4. Створення власного сервісу

### 1. Створення директорії для лог-файлу

```bash
mkdir -p ~/homework4_logs
```

### 2. Створення bash-скрипта у домашньому каталозі

```bash
cat > ~/date_writer.sh <<'EOF'
#!/bin/bash

while true
do
    date >> "$HOME/homework4_logs/date.log"
    sleep 1
done
EOF
```

### 3. Надання прав на виконання скрипту

```bash
chmod +x ~/date_writer.sh
```

### 4. Створення systemd-сервісу

```bash
sudo tee /etc/systemd/system/myscript.service > /dev/null <<EOF
[Unit]
Description=My date writer service
After=network.target

[Service]
Type=simple
User=$USER
Environment=HOME=$HOME
ExecStart=$HOME/date_writer.sh
Restart=always

[Install]
WantedBy=multi-user.target
EOF
```

### 5. Оновлення systemd

```bash
sudo systemctl daemon-reload
```

### 6. Запуск сервісу

```bash
sudo systemctl start myscript.service
```

### 7. Перевірка статусу сервісу

```bash
systemctl status myscript.service --no-pager
```

### 8. Перевірка, що дані записуються у файл

```bash
sleep 5
tail -n 10 ~/homework4_logs/date.log
```

У файлі мають з’явитися рядки з поточною датою та часом.

### 9. Додавання сервісу в автозавантаження

```bash
sudo systemctl enable myscript.service
```

---

## Додатково: зупинка власного сервісу після перевірки

Якщо не потрібно залишати сервіс працювати постійно:

```bash
sudo systemctl stop myscript.service
```

Якщо також потрібно прибрати його з автозавантаження:

```bash
sudo systemctl disable myscript.service
```
