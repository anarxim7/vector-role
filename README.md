# Ansible Role: Vector

Роль предназначена для автоматической установки и настройки
сборщика логов Vector.

## Возможности

-  Скачивание и установка Vector.
-  Настройка сбора системных журналов.
-  Передача логов в ClickHouse.
-  Настройка автозапуска службы.
-  Автоматический перезапуск при изменении конфигурации.

## Требования

-  Debian/Ubuntu amd64.
-  Ansible Core 2.14 или выше.
-  Права sudo.
-  Доступ к сети Интернет.
-  Настроенная база данных ClickHouse.

## Переменные роли

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| vector_version | 0.39.0 | Версия Vector |
| vector_log_path | /var/log/*.log | Путь к логам |
| vector_read_from | end | Начальная позиция чтения |
| vector_clickhouse_host | 127.0.0.1 | Адрес ClickHouse |
| vector_clickhouse_port | 8123 | HTTP-порт ClickHouse |
| vector_clickhouse_database | logs | База данных |
| vector_clickhouse_table | vector_logs | Таблица |
| vector_clickhouse_user | vector | Пользователь ClickHouse |
| vector_clickhouse_password | пустая строка | Пароль через Ansible Vault |

## Внутренние переменные

-  vector_package_url — адрес DEB-пакета.
-  vector_config_dir — каталог конфигурации.
-  vector_config_file — конфигурационный файл.
-  vector_service_name — название службы.

## Пример использования

```yaml
---
- name: Install Vector
  hosts: vector
  become: true
  roles:
    - role: vector-role
      vector_clickhouse_host: "192.168.10.10"
      vector_clickhouse_password: "{{ vault_vector_password }}"
```

## Проверка работы

```bash
sudo systemctl status vector
sudo vector validate /etc/vector/vector.yaml
sudo journalctl -u vector -n 50
```

## Версия роли

1.0.0
