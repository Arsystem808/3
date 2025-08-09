
# CapIntel AI (GPT-5 • OFFLINE V3)

Фиксы:
- Автоисправление раскладки (RU→EN), тикер всегда в UPPERCASE.
- Диагностика: путь к data/, список CSV, принятый тикер и его Unicode-коды.
- Фолбэки: Yahoo → Local CSV → Synthetic (как крайняя мера), чтобы приложение ВСЕГДА работало.
- Если нет ключа OpenAI — генерируется хороший локальный текст без вызова API (для оффлайн-демо).

Запуск:
1) `pip install -r requirements.txt`
2) (опционально) добавить ключ в `.streamlit/secrets.toml`
3) `streamlit run app.py`
