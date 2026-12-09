# Стек мониторинга Docker-сервера (Prometheus + Grafana)

Конфигурация развёртывания стека наблюдаемости на виртуальной машине `devops-vm` (Практическая работа № 14).

## Состав файлов

- `compose.yml` — описание сервисов `prometheus`, `grafana`, `node-exporter`, `cadvisor` и учебного контейнера `demo` (сетевой режим `network_mode: host`, привязка к `127.0.0.1`, именованные тома `prometheus-data` и `grafana-data`).
- `prometheus.yml` — конфигурация периодического сбора метрик (`scrape_interval: 15s`) с источников `prometheus`, `node` и `cadvisor`.
- `datasources.yml` — автоматический провижининг источника данных Prometheus (`uid: prometheus-lab`) для Grafana.
- `dashboard.json` — экспортированный дашборд Grafana (`DevOps VM — Гаврилов`) с панелями CPU/RAM сервера, CPU/RAM контейнеров и статуса `up`.

## Порядок запуска

1. На виртуальной машине в каталоге с конфигурацией проверьте валидность файлов и запустите стек:
   ```bash
   sudo docker compose config -q
   sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
   sudo docker compose up -d
   sudo docker compose ps
   ```
2. На управляющем узле откройте SSH-туннель для доступа к веб-интерфейсам без открытия портов в UFW:
   ```bash
   ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
     -L 127.0.0.1:9090:127.0.0.1:9090 \
     -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.101
   ```
3. Откройте в браузере `http://127.0.0.1:9090` (Prometheus) и `http://127.0.0.1:3000` (Grafana).
4. Для штатной остановки без потери накопленных метрик и дашбордов используйте `sudo docker compose down` (без флага `-v`).
