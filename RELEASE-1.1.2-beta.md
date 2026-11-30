# SysAdmin Hub 1.1.2 Beta — Project-first tasks

## Русский
- **Обновлённая сборка:** выбор одной из 12 иконок устройств (сервер, диск/NAS, роутер, коммутатор, Wi-Fi, компьютер, ноутбук, ИБП, принтер, камера, облако, другое). Иконки сохраняются в профиле, отображаются в списках, поиске и связанных задачах. Для старых узлов предусмотрен автоматический подбор.
- Широкая кнопка «Создать задачу» под фильтрами и быстрый плюс у каждого проекта.
- Сначала выбирается проект или создаётся новый с иконкой, цветом и необязательной картинкой. Оформление существующих проектов можно менять.
- Единая компактная форма задачи: название, описание, приоритет, срок, необязательная привязка устройства (выбор или создание), чек-лист.
- Чек-лист с выполненными пунктами и прогрессом; старые подзадачи используются без миграции.
- Связанные задачи доступны в карточке оборудования и глобальном поиске.
- Круг общего прогресса фиксирован 56 × 56 px; скрыты полосы прокрутки, в том числе при запуске. Заставка сохранена.
- Ключ хранилища и идентификатор приложения сохранены. Публичная сборка содержит пустое рабочее пространство, без личных или корпоративных данных.

Проверены синтаксис JavaScript и базовые сценарии с имитацией DOM. Проверка на реальном Android, включая выбор изображения, ещё необходима. Перед обновлением сделайте JSON-бэкап.

## English
- **Updated build:** choose from 12 device icons, including server, disk/NAS, router, switch, Wi-Fi, desktop, laptop, UPS, printer, camera, cloud and other. Icons persist in device profiles and appear in lists, search and linked tasks. Existing devices receive a suggested icon based on their name and role.
- Project-first task creation with a wide create button and a quick-add button on each project.
- Choose project icon, color and optional image; edit existing project appearance.
- Compact task editor with priority, deadline, optional existing or new device, and a checklist.
- Existing subtasks are reused as checklist items without a data migration.
- Consistent task rows in projects, global search and device profiles.
- Fixed square progress ring; hidden scroll indicators, including during startup. Splash screen retained.
- Existing application ID and storage key preserved. The public build starts with an empty workspace and includes no personal or company data.

JavaScript syntax and mocked-DOM scenarios passed. Real Android testing, including image selection, is still needed. Export a JSON backup before updating.
