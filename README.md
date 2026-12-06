Этот README на русском языке. [README_en](README_en.md) English version.
![CI](https://github.com/hidak0/homelab/actions/workflows/ci.yml/badge.svg)

# Homelab

Короткое описание: DevOps практическая лаборатория, запущенная на локальной VM (libvirt/KVM на Linux).
Цель: Освоить основы DevOps на практике: Linux, Docker, CI/CD.

## Что внутри

- hello-app: маленький Flask API, упакованный в Docker.
- compose.yaml: Compose файл, чтобы приложение и PostgreSQL запускались вместе.
- CI: GitHub Actions запускают тесты и собирают Docker-образ на каждый push.

## Окружение

- Host: CachyOS, libvirt/KVM, virt-manager
- VM: Debian 13, SSH key auth only, ufw firewall

## Что нужно для запуска на VM

- Docker
- Docker Compose
- Git

## Как запустить

1. Скопируйте `.env.example` в `.env` командой `cp .env.example .env` и установите свой пароль.
2. Внутри VM пропишите `docker compose up -d --build`.
3. Также пропишите внутри VM `curl localhost:5000` для проверки доступности приложения. В выводе должно быть `{"status":"ok"}`.

## Что пошло не так и чему это научило

- **VM не получала IP.** Запрос DHCP был виден через `tcpdump` на мосту
  `virbr0`, но в логе dnsmasq его не было. Причина: на хосте работали два
  файрвола (ufw и отдельная таблица в `/etc/nftables.conf`), и пакет
  должен пройти оба. Разрешения в ufw было недостаточно.
- **Docker и ufw.** Опубликованные порты Docker открываются в обход ufw.
- **Compose.** healthcheck и `depends_on`: приложение стартует, только когда
  база готова; данные базы живут в томе и переживают `docker compose down`.

## Следующие шаги

- Опубликовать образ в GitHub Container Registry
- Практика Ansible для конфигурации VM
- Мониторинг с Prometheus и Grafana