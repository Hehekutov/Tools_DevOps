# Мониторинг учебной Ubuntu VM

Используйте выделенную учебную VM с rootful Docker, Compose и каталогом /var/lib/docker. cAdvisor работает в привилегированном режиме и имеет доступ к Docker API. Не запускайте этот стек на общем сервере. Для одноядерной VM включён сбор только CPU и памяти контейнеров Docker.

В каталоге monitoring выполните команды ниже.

~~~bash
docker compose config -q
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:9090/-/ready
~~~

Все интерфейсы слушают loopback. Пример проброса на локальную машину через SSH на порт 2222 виртуальной машины приведён ниже. Подставьте свой адрес и имя.

~~~bash
ssh -N -p 2222 -L 127.0.0.1:23000:127.0.0.1:3000 -L 127.0.0.1:29090:127.0.0.1:9090 devops@127.0.0.1
~~~

В Grafana на http://127.0.0.1:23000 смените начальный пароль. Импортируйте dashboard.json через Dashboards → Import. Источник prometheus-lab создаётся из datasources.yml. Проверьте три источника на http://127.0.0.1:29090/targets. Временные ряды хранятся в томе prometheus-data, дашборды и учётные записи в grafana-data.

Для эксперимента остановите только node-exporter на 45 секунд, затем запустите его и проверьте up. После работы выполните docker compose down без флага удаления томов.
