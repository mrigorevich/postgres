# Vagrant-стенд c Postgres
## Описание/Пошаговая инструкция выполнения домашнего задания:
1) Настроить hot_standby репликацию с использованием слотов<br>
2) Настроить правильное резервное копирование<br>
_____________________________________________________________________________________________
В [Vagrantfile](https://github.com/mrigorevich/postgres/blob/main/Vagrantfile) пропишем установку нужных пакетов. <br>
`vagrant up`<br>
Проверим установку на ВМ master:<br>
`systemctl status postgresql`<br><br>
<img width="614" height="174" alt="image" src="https://github.com/user-attachments/assets/c5c579ed-8f17-4117-be89-e5d75be4b326" /><br><br>
<img width="617" height="49" alt="image" src="https://github.com/user-attachments/assets/24570c06-f018-4ec3-b18f-4a81ffbbfa9f" /><br><br>
Создадим пользователя для репликации и базу данных на ВМ master.<br>
`sudo -u postgres psql`<br>
`CREATE USER replicator WITH REPLICATION Encrypted PASSWORD 'Otus2022!';`<br>
`CREATE DATABASE otus_test;`<br>
`\l`<br><br>
<img width="621" height="171" alt="image" src="https://github.com/user-attachments/assets/f65c0ffb-dc6c-43aa-85f9-240b3a3a81e0" /><br><br>
`exit`<br><br>
Настроим репликацию.<br>
`nano /etc/postgresql/14/main/postgresql.conf`<br>
[postgresql.conf](https://github.com/mrigorevich/postgres/blob/main/postgresql.conf)<br>
Параметры подключения:<br>
`nano /etc/postgresql/14/main/pg_hba.conf`<br><br>
<img width="974" height="67" alt="image" src="https://github.com/user-attachments/assets/d0e0003f-7e85-4f51-9dfc-73466e494cd2" /><br><br>
`systemctl restart postgresql`<br>
`cp /etc/postgresql/14/main/postgresql.conf /home/vagrant/shared/` # скопируем конфиг<br><br>
На ВМ slave:<br><br>
`systemctl stop postgresql`<br>
`rm -rf /var/lib/postgresql/14/main/*`<br>
`pg_basebackup -h 192.168.56.10 -U replicator -D "/var/lib/postgresql/14/main/" -R -P`<br>
`chown -R postgres:postgres /var/lib/postgresql/14/main`<br>
`nano /etc/postgresql/14/main/postgresql.conf`<br><br>
<img width="521" height="148" alt="image" src="https://github.com/user-attachments/assets/24a81fe5-79ce-436f-a85d-eb231a9a9b6d" /><br><br>
`systemctl start postgresql`<br>
`sudo -u postgres psql`<br>
`select * from pg_stat_wal_receiver;`<br>
`\l`<br><br>
<img width="974" height="84" alt="image" src="https://github.com/user-attachments/assets/3f48ecf9-db78-4e19-a2f7-46d63dcb9569" /><br><br>
<img width="424" height="178" alt="image" src="https://github.com/user-attachments/assets/eeba3154-30b5-41b8-ab84-3c457792167f" /><br><br>
Репликация выполняется.<br><br>
Настройка резервного копирования.<br><br>
На ВМ barman:<br><br>
`sudo su - barman`<br>
`cd && pwd<br>
/var/lib/barman` # домашний каталог barman<br>
`ssh-keygen -t rsa -b 4096`<br>
`nano ~/.pgpass` # 192.168.56.10:5432:*:barman:Otus2022!<br>
`chmod 600 .pgpass`<br>
`logout` # дальше root<br>
`cp /var/lib/barman/.ssh/authorized_keys /home/vagrant/shared/`<br><br>
На ВМ master:<br><br>
`mkdir /var/lib/postgresql/.ssh`<br>
`cp /home/vagrant/shared/authorized_keys /var/lib/postgresql/.ssh/`<br>
`chown -R postgres:postgres /var/lib/postgresql/.ssh`<br>
`chmod 600 /var/lib/postgresql/.ssh/authorized_keys`<br>
`su postgres`<br>
`cd`<br>
`ssh-keygen -t rsa -b 4096`<br>
`exit`<br>
`cp /var/lib/postgresql/.ssh/id_rsa.pub /home/vagrant/shared/`<br>
`sudo -u postgres psql`<br>
`CREATE USER barman WITH SUPERUSER REPLICATION Encrypted PASSWORD 'Otus2022!';`<br>
`exit`<br>
`nano /etc/postgresql/14/main/pg_hba.conf`<br><br>
<img width="974" height="65" alt="image" src="https://github.com/user-attachments/assets/bd897012-c2e2-4f9b-aed4-da804abbad9f" /><br><br>
`systemctl restart postgresql`<br><br>
Создаем тестовую базу.<br><br>
`CREATE DATABASE otus;`<br>
`\c otus;`<br>
`CREATE TABLE test (id int, name varchar(30));`<br>
`INSERT INTO test VALUES (1, 'alex');`<br><br>
На ВМ barman:<br><br>
`cat /home/vagrant/shared/id_rsa.pub | tee -a /var/lib/barman/.ssh/authorized_keys > /dev/null`<br>
`psql -h 192.168.56.10 -U barman -d postgres`<br><br>
<img width="974" height="141" alt="image" src="https://github.com/user-attachments/assets/14cdd6d6-af85-4d82-8692-13d9a4fcda0c" /><br><br>
`psql -h 192.168.56.10 -U barman -c "IDENTIFY_SYSTEM" replication=1`<br><br>
<img width="974" height="120" alt="image" src="https://github.com/user-attachments/assets/3f1af16a-ed85-4635-a07e-93cbc8fcae47" /><br><br>
В файле /etc/[barman.conf](https://github.com/mrigorevich/postgres/blob/main/barman.conf) меняем настройки под наши нужды. Создаем файл /etc/barman.d/master.conf<br><br>
`touch master.conf`<br>
`chown barman:barman master.conf`<br>
`nano /etc/barman.d/master.conf`[#master.conf](https://github.com/mrigorevich/postgres/blob/main/master.conf)<br><br>
<img width="580" height="254" alt="image" src="https://github.com/user-attachments/assets/4cf3b8af-8805-4e3e-bdff-31fab1ff0b7f" /><br><br>
`su barman`<br>
`barman switch-wal master`<br>
`barman cron`<br>
`barman check master`<br><br>
<img width="667" height="516" alt="image" src="https://github.com/user-attachments/assets/bc2d2f6b-fdd4-4aa6-8b09-6f774eb0657a" /><br><br>
`barman backup master`<br><br>
<img width="625" height="301" alt="image" src="https://github.com/user-attachments/assets/a9953193-0238-4bad-8227-bde841e11fef" /><br><br>
Бэкап работает штатно.
