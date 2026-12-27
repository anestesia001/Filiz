1) Подготовить с помощью terraform инфраструктуру для приложения https://github.com/anestesia001/webhook-delivery-service

| Сервер        | CPU | RAM (ориентир) | Назначение         |
| ------------- | --: | -------------: | ------------------ |
| staging       |   2 |         2–4 ГБ | Тестовое окружение |
| production    |   2 |           4 ГБ | Целевое окружение  |
| monitoring    |   2 |           4 ГБ | Мониторинг и логи  |

<img width="539" height="272" alt="image" src="https://github.com/user-attachments/assets/91ef562f-fd80-42f9-849e-38c68ba56240" />

2) Написать роли ansible для установки
    - docker
    - nginx
    - создания пользователей и директорий
3) Написать playbook ansible, проверяющий:
    - свободное место и inode;
    - доступность Docker Daemon и Container Registry;
    - доступность необходимых портов и зависимостей;
    - существование конфигураций и права на директории;
    - наличие свободного места для новой версии и резервирования;
    - отсутствие конфликтующего процесса деплоя;
    - доступность БД после её первоначального развёртывания.
4) Докеризовать API, Worker и demo receiver
5) Написать пайплайн, состоящий из этапов
    - Checkout
    - Lint
    - Unit tests
    - Secret scanning
    - Build
    - Image scanning
    - Push
    - Deploy staging
    - Integration tests
    - Deploy production
    - Verify

Команды для тестов приложения:
```bash
pip install -r requirements-dev.txt
ruff check .
python -m pytest -m 'not integration' --junitxml=reports/unit.xml
RUN_INTEGRATION=1 TEST_API_URL=http://staging.example.internal \
  python -m pytest -m integration --junitxml=reports/integration.xml
```
6) Подключить развернутое приложение к мониторингу
