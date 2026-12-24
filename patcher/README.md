# Patcher database

Зашифрованные файлы базы патчера ShizMan.

- `patcher-db.enc` — история профилей патчера: `source_pkg`, версия, прошивка/модель, `profile_sig`, вердикт/причина, успех, `new_pkg`, `methods`.
- `primitives.enc` — справочник примитивов патчера (id, где применяется, триггер, действие).

Оба файла — JSON-конверт `shizlist-encrypted` (PBKDF2-HMAC-SHA256 600000 итераций + AES-256-GCM), совместимый с зашифрованными списками ShizCatalog.
Резервные снимки базы также загружаются в Koofr, папка `Methods`.
