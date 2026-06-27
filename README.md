# Lighthouse Role

Роль для установки и настройки Lighthouse.

## Переменные

| Параметр | Описание | Значение по умолчанию |
|----------|----------|----------------------|
| `lighthouse_repo` | Репозиторий | `https://github.com/VKCOM/lighthouse.git` |
| `lighthouse_branch` | Ветка | `master` |
| `lighthouse_path` | Путь установки | `/usr/share/nginx/lighthouse` |
| `listen_port` | Порт | `80` |
| `server_name` | Имя сервера | `_` |
| `clickhouse_host` | Хост ClickHouse | `localhost` |
| `clickhouse_port` | Порт ClickHouse | `8123` |

## Использование

```yaml
- hosts: lighthouse
  roles:
    - role: lighthouse
      vars:
        clickhouse_host: "192.168.1.10"
        listen_port: 8080