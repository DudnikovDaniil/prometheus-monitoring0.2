# Домашнее задание к занятию «Prometheus. Часть 2»

**Студент:** Dudnikov Daniil  
**ОС:** Ubuntu 24.04.3

---

## Задание 1: Создание правила оповещения в Prometheus

### Выполненные действия:
- Создан файл с правилом оповещения
- Добавлен в конфиг Prometheus
- Проверена работа правила

### Результат:
**Правила оповещений:**
![Alert Rules](screenshots/task1-alert-rules.png)

**Алерт в статусе FIRING:**
![Alert Firing](screenshots/task1-alert-firing.png)

---

## Задание 2: Установка Alertmanager и интеграция с Prometheus

### Выполненные действия:
- Установлен Alertmanager
- Настроена интеграция с Prometheus
- Проверена отправка оповещений

### Результат:
**Алерты в Prometheus:**
![Prometheus Alerts](screenshots/task2-prometheus-alerts.png)

**Алерты в Alertmanager:**
![Alertmanager](screenshots/task2-alertmanager.png)

---

## Задание 3: Экспортёр метрик Docker

### Выполненные действия:
- Активирован экспортёр метрик Docker
- Подключен к Prometheus
- Проверен эндпоинт

### Результат:
**Эндпоинт метрик Docker:**
![Docker Metrics Endpoint](screenshots/task3-docker-endpoint.png)

**Таргеты в Prometheus:**
![Prometheus Targets](screenshots/task3-prometheus-targets.png)

---

## Задание 4*: Создание дашборда Grafana

### Выполненные действия:
- Создан кастомный дашборд
- Добавлены метрики Docker и системные метрики
- Настроена визуализация

### Результат:
![Custom Grafana Dashboard](screenshots/task4-grafana-dashboard.png)

---

## Общий вывод

**Все задания второй части выполнены:**
- Настроены оповещения в Prometheus
- Интегрирован Alertmanager
- Подключен Docker экспортёр
- Создан кастомный дашборд Grafana

**Задание полностью выполнено!**
