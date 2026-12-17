### Данил Наталичев — Data Engineer (ETL / DWH / Data Quality)

Проектирую пайплайны батч- и потоковой обработки данных, настраиваю автоматический контроль качества (Data Quality Gates) и профилирование датасетов.

* **Telegram:** [@Alafur](https://t.me)
* **Почта:** [kapowew@yandex.ru](mailto:kapowew@yandex.ru)
* **Локация:** Ставрополь (удалённо)

---

#### Навигация по коду

* **[fraud-detection-platform](https://github.com)** — End-to-end платформа скоринга финансовых транзакций (Lambda-архитектура в Docker Compose).  
  *Стек:* Python, Scala, Apache Airflow, PySpark, Spark Structured Streaming, Kafka (KRaft), PostgreSQL, FastAPI.  
  *Реализовано:* `pre-check` валидация входных данных, DQ-гейт перед обновлением витрины `merchant_risk_metrics`, идемпотентный синк (`ON CONFLICT DO NOTHING`) из стриминга в Postgres, REST API на Pydantic v2.

*(Сюда добавь ещё 1–2 открытых репозитория в том же формате: ссылка → суть задачи → ключевые инженерные детали, например, скрипт аудита датасетов или асинхронного бота).*

---

#### Технический фокус

* **ETL и оркестрация:** Apache Airflow (проектирование DAG, ветвление, проверка целостности), PySpark (расчёт витрин), Spark Structured Streaming, Kafka.
* **Хранилища и SQL:** PostgreSQL, Oracle, SQLite — оконные функции, проектирование схем, оптимизация запросов, идемпотентная загрузка.
* **Data Quality:** профилирование сырых данных, поиск дубликатов и аномалий, аудит разметки (опыт подготовки данных для промышленного CV-проекта и научной статьи в Scopus).
* **Инфраструктура:** Docker, Docker Compose, Linux, Git, FastAPI / aiohttp.

