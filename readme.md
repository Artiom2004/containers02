# Лабораторная работа: Виртуальная машина и LAMP-стек

Артем Рожков 
I-2402

---

## Задача

Установить Debian в виртуальной машине QEMU, развернуть LAMP-стек, настроить виртуальные хосты Apache для WordPress и PhpMyAdmin.

---

## Ход работы

### Создание образа диска

```bash
qemu-img create -f qcow2 debian.qcow2 8G
```

Создал виртуальный диск 8 ГБ в формате qcow2. Этот формат удобен тем, что реально занимает на диске столько места, сколько в него записано, а не все 8 ГБ сразу.

### Установка ОС

```bash
qemu-system-x86_64 -hda debian.qcow2 -cdrom dvd/debian.iso -boot d -m 2G
```

Установил Debian с параметрами: имя машины — `debian`, хост — `debian.localhost`, пользователь — `user`. После установки запустил машину с пробросом портов:

```bash
qemu-system-x86_64 -hda debian.qcow2 -m 2G -smp 2 \
  -device e1000,netdev=net0 \
  -netdev user,id=net0,hostfwd=tcp::1080-:80,hostfwd=tcp::1022-:22
```

### Установка LAMP

```bash
su
apt update -y
apt install -y apache2 php libapache2-mod-php php-mysql mariadb-server mariadb-client unzip
```

Установленные пакеты:  `apache2` — веб-сервер, `php` + `libapache2-mod-php` —  интерпретатор PHP для Apache, `php-mysql` — работа PHP с базой данных, `mariadb-server/client` — СУБД, `unzip` — распаковка архивов.

### Установка PhpMyAdmin и WordPress

```bash
wget https://files.phpmyadmin.net/phpMyAdmin/5.2.2/phpMyAdmin-5.2.2-all-languages.zip
wget https://wordpress.org/latest.zip
unzip phpMyAdmin-5.2.2-all-languages.zip && mv phpMyAdmin-5.2.2-all-languages /var/www/phpmyadmin
unzip latest.zip && mv wordpress /var/www/wordpress
```

### База данных для WordPress

```bash
mysql -u root
CREATE DATABASE wordpress_db;
CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Виртуальные хосты Apache

Создал два файла конфигурации в `/etc/apache2/sites-available/`:

`01-phpmyadmin.conf` —  DocumentRoot `/var/www/phpmyadmin`, ServerName `phpmyadmin.localhost`  
`02-wordpress.conf` — DocumentRoot `/var/www/wordpress`, ServerName `wordpress.localhost`

Активировал хосты и добавил записи в `/etc/hosts`:

```bash
a2ensite 01-phpmyadmin && a2ensite 02-wordpress
systemctl restart apache2
```

```
 127.0.0.1 phpmyadmin.localhost
 127.0.0.1 wordpress.localhost
```

После этого оба сайта открылись по адресам `http://wordpress.localhost:1080` и `http://phpmyadmin.localhost:1080`.

### uname -a

Команда выводит информацию о ядре: его версию, имя хоста, дату сборки и архитектуру. Пример:
```
Linux debian 6.1.0-21-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.90-1 x86_64 GNU/Linux
```

---

## Ответы на вопросы

  **Как скачать файл через wget?**  
`wget <URL>` — скачает файл в текущую папку. Флагб `-O name.zip` задаёт имя, `-c` продолжает прерванную загрузку.

  **Зачем каждому сайту своя БД и пользователь?**  
Для изоляции: если один сайт взломают, злоумышленник не получит доступ к данным другого.

**Как сменить порт PhpMyAdmin на 1234?**  
В файле `/etc/mysql/mariadb.conf.d/50-server.cnf` изменить `port = 1234`, затем `systemctl restart mariadb`.

  **Преимущества виртуализации?**  
Изоляция среды, возможность  снапшотов, воспроизводимость окружения и безопасное тестирование — всё без риска для хостовой машины.

  **Зачем настраивать время на сервере?**  
Без корректного времени  ломаются логи, SSL-сертификаты, cron-задачи и синхронизация данных между сервисами.

  **Сколько занимает виртуальный диск?**  
Несмотря на размер  8 ГБ, файл `debian.qcow2` после установки весит около 1,5–2 ГБ — qcow2 выделяет место только под реальные данные.

  **Рекомендации по разбиению диска?**  
Выносить  `/var`, `/home`, `/tmp` в отдельные разделы. Главная причина — если  /var переполнится логами или данными БД, система не упадёт, а корневой раздел останется в рабочем состоянии.
 
---

## Выводы

В ходе работы я развернул полноценный веб-стек  внутри виртуальной машины,  не затронув хостовую систему. Разобрался с базовой  настройкой Apache (виртуальные хосты), MariaDB и QEMU. Виртуализация оказалась удобным инструментом для такого рода задач — среду легко воспроизвести и откатить.

---
