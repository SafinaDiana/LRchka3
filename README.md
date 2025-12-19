# LRchka3
### Лабораторная работа: Основы Ansible в DevOps
#### 1. Установка Ansible на управляющую машину (Linux/WSL)
Обновили пакеты пакеты системы с помощью команд
```
sudo apt update
sudo apt upgrade -y
```

Установили и проверили python
```
sudo apt install -y python3 python3-pip python3-venv
python3 --version
```
<img width="758" height="254" alt="image" src="https://github.com/user-attachments/assets/5510f406-710e-412f-9f8d-384252316af8" />

Установили и проверили Ansible


```
sudo apt install -y ansible
```

<img width="914" height="183" alt="image" src="https://github.com/user-attachments/assets/5bec6360-5541-466c-986a-fde13a99195b" />

<img width="912" height="297" alt="image" src="https://github.com/user-attachments/assets/27cec450-6cc8-4022-92c8-cbd585141df1" />

#### 2. Подготовка SSH ключей для управляемых машин
Сгенерировали SSH ключевую пару

```
ssh-keygen -t rsa -b 4096 -f ~/.ssh/ansible_key -N ""
```
<img width="923" height="464" alt="image" src="https://github.com/user-attachments/assets/2784d509-b63a-4128-a323-9cbb77c50ee6" />

Проверили ключи:

```
ls -la ~/.ssh/ansible_key*
```

<img width="926" height="95" alt="image" src="https://github.com/user-attachments/assets/87a48b78-44f3-4421-9014-b33535d635b0" />

Установили права доступа на приватный ключ

```
chmod 600 ~/.ssh/ansible_key
```
<img width="860" height="52" alt="image" src="https://github.com/user-attachments/assets/54d5f317-c9b2-4617-9b52-d38b1dbf2d2d" />

#### 3. Запуск управляемого контейнера в Docker
Перенесли готовые файлы Dockerfile и docker-compose.yml

Собрали и запустили контейнер в фоновом режиме

```
# Перейдите в директорию с docker-compose.yml
cd /mnt/c/LRchka3

# Сборка образа
sudo docker-compose build

# Запуск контейнера в фоновом режиме
sudo docker-compose up -d
```

<img width="930" height="694" alt="image" src="https://github.com/user-attachments/assets/203e09b9-512a-4be6-b15a-d46895706d4e" />

<img width="928" height="149" alt="image" src="https://github.com/user-attachments/assets/e9fab614-d1ec-4f45-abff-cf4248ad95ed" />

Проверили запущенный контейнер

```
docker-compose ps
```

<img width="928" height="185" alt="image" src="https://github.com/user-attachments/assets/f6ce5e7c-3ae5-46ff-a38a-eca27fe8f0d8" />

Скопировали публичный SSH ключ в контейнер

```
# Создаёте директорию .ssh в контейнере и копируете публичный ключ
sudo docker exec ansible-managed-host mkdir -p /home/ansible/.ssh

sudo docker cp ~/.ssh/ansible_key.pub ansible-managed-host:/home/ansible/.ssh/authorized_keys

# Установка правильных прав доступа
docker exec ansible-managed-host chown -R ansible:ansible /home/ansible/.ssh
docker exec ansible-managed-host chmod 700 /home/ansible/.ssh
docker exec ansible-managed-host chmod 600 /home/ansible/.ssh/authorized_keys
```

<img width="925" height="219" alt="image" src="https://github.com/user-attachments/assets/f15855e8-b01d-4ccb-aa85-ef5813978d71" />

#### 4. Проверка SSH подключения к контейнеру
Проверили SSH подключение к контейнеру с помощью следующих команд:

```
ssh -i ~/.ssh/ansible_key -p 2222 ansible@localhost
```

Выход из контейнера из контейнера осуществляется по команде:

```
exit
```

<img width="926" height="789" alt="image" src="https://github.com/user-attachments/assets/e39c1f81-aa2b-403c-9dcc-759fc14ed597" />

#### 5. Создание инвентарного файла Ansible (inventory)
Проверили созданный ранее файл 'inventory.ini' с помощью команды:

```
ansible-inventory -i inventory.ini --list
```

Результат на рисунке ниже.

<img width="939" height="647" alt="image" src="https://github.com/user-attachments/assets/3aa7855c-90b3-4206-8967-7339727b864f" />

#### 6. Проверка подключения Ansible к управляемому хосту
Протестировали ping

```
ansible -i inventory.ini managed_hosts -m ping
```

<img width="933" height="139" alt="image" src="https://github.com/user-attachments/assets/48fc12fe-9db2-4b44-b74f-8c33e40b47b8" />

Собрали информацию о системе:

```
ansible -i inventory.ini managed1 -m setup
```

Вывод на экране:

<img width="941" height="761" alt="image" src="https://github.com/user-attachments/assets/10480322-6493-4255-bef2-d7ef65e658a1" />

Выполнили простую команду:

```
ansible -i inventory.ini managed1 -m command -a "uname -a"
```

<img width="918" height="115" alt="image" src="https://github.com/user-attachments/assets/a69dfa04-ff96-4331-9edd-21587bd1c76a" />

#### 7. Создание и запуск Ansible Playbook
Структура проекта выглядит следующим образом:

```
project/
├── Dockerfile
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
└── README.md
```

Использовали готовый playbook из методических указаний и запустили playbook

```
# Запуск playbook
ansible-playbook -i inventory.ini playbook.yml
```

Результат на рисунке:

<img width="1834" height="852" alt="image" src="https://github.com/user-attachments/assets/362fe129-9736-4f23-ab71-859353b0fac9" />

#### 8. Задания для выполнения
#### Задание 1: Базовое подключение

Задание 1 было выполнено в ходе выполнения первых 7 шагов.

#### Задание 2: Базовые ad-hoc команды
Получили информацию о ядрах CPU управляемого хоста:

```
ansible -i inventory.ini managed1 -m setup -a "filter=ansible_processor_cores"
```

Проверили свободное место на диске:

```
ansible -i inventory.ini managed1 -m command -a "df -h"
```

Получили список всех пользователей:

```
ansible -i inventory.ini managed1 -m command -a "cat /etc/passwd"
```

Изменили временную зону хоста на UTC:

```
ansible -i inventory.ini managed1 -m command -a "timedatectl set-timezone UTC"
```

Вывод введенных команд представлен на изображении:

<img width="1413" height="932" alt="image" src="https://github.com/user-attachments/assets/fd195b98-1926-4876-97df-00142267638f" />

#### Задание 3: Работа с файлами
Создали новый playbook task3_files.yml:

```
---
- name: Work with files
  hosts: managed_hosts
  tasks:
    - name: Create multiple directories
      file:
        path: /tmp/{{ item }}
        state: directory
        mode: '0755'
      loop:
        - test_dir1
        - test_dir2
        - test_dir3

    - name: Create files in directories
      copy:
        content: "This is {{ item }} file\n"
        dest: /tmp/{{ item }}/content.txt
      loop:
        - test_dir1
        - test_dir2
        - test_dir3

    - name: Display files
      command: cat /tmp/{{ item }}/content.txt
      loop:
        - test_dir1
        - test_dir2
        - test_dir3
      register: file_content

    - name: Show file contents
      debug:
        msg: "{{ item.stdout }}"
      loop: "{{ file_content.results }}"
```
      
Запустили playbook:

```
ansible-playbook -i inventory.ini task3_files.yml
```

Результат представлен на изображении:

<img width="1879" height="755" alt="image" src="https://github.com/user-attachments/assets/c41d31db-fc75-48cd-b957-5649795d8df1" />

