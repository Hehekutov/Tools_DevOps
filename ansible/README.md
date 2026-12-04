# Ansible

Управляемый узел — учебная Ubuntu Server 24.04 amd64 с адресом 192.168.56.101 в сети Host-only. Inventory bootstrap.ini использует student для чистого стенда. На действующей VM prod.ini использует devops, порт 2222 и ключ ~/.ssh/devops_vm управляющей учётной записи. Подлинность ключа хоста проверяется через known_hosts.

Роли выполняются в порядке base → ssh → nginx → app. Base устанавливает Docker, ssh настраивает доступ и UFW, nginx настраивает reverse proxy, app обновляет контейнер. Образ ghcr.io/hehekutov/devops-ci-app разворачивается по полному SHA. До первого запуска задайте DEVOPS_APP_SHA равным опубликованному SHA из ГХСР. Для контрольной работы значение передаётся автоматически как app_tag из GITHUB_SHA.

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory --graph
ansible-playbook -i inventory/bootstrap.ini site.yml --syntax-check
ansible-playbook site.yml --syntax-check
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ansible-playbook site.yml
ansible-playbook verify.yml
curl --fail --silent --show-error http://192.168.56.101/health
```

Nginx публикует порт 80. Контейнер доступен на 127.0.0.1:5001, контрольный маршрут — /health. Порт 5000 используется предыдущей практической работой. Во время контрольной запуск site.yml для выполнения заданий производится через CI. SSH-ключ хранится в домашнем каталоге управляющей учётной записи.

## Деплой приложения на подготовленной VM

Если Docker уже установлен и доступен пользователю, выполните роль приложения локально на VM. Для учебного экземпляра использован свободный порт 5001. Требуется установленная коллекция community.docker.

```bash
ansible-playbook -i localhost, app-only.yml -e app_host_port=5001
curl --fail --silent --show-error http://127.0.0.1:5001/health
```

При работе на VM в каталоге `~/devops-lab-pr11/ansible` используется Ansible из `../venv/bin`. Путь к коллекциям задаётся переменной `ANSIBLE_COLLECTIONS_PATH=$HOME/devops-lab-pr11/collections`.
