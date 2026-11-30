# SysAdmin Hub

**A clean, local-first Android workspace for system administrators.**  
**Лаконичное Android-приложение для системных администраторов с локальным хранением данных.**

[English](#english) · [Русский](#русский)

---

## English

SysAdmin Hub brings everyday sysadmin work into one private workspace on your Android device. Keep tasks, server and hardware profiles, maintenance routines, and scripts organized — without creating an account or relying on a cloud service.

### What's new in 1.1.2 Beta
Project-first task creation, customizable project and device icons, compact checklists, optional device links, and a fixed progress ring. See [release notes](RELEASE-1.1.2-beta.md).

### Features
- **Tasks & projects** — sections, priorities, progress tracking, and task search.
- **Server inventory** — detailed profiles for servers and network devices: CPU, RAM, motherboard, GPU, storage, OS, IP addresses, services, and notes.
- **Maintenance** — recurring and manual maintenance routines.
- **Scripts** — organize PowerShell, CMD, and other operational snippets.
- **Backup & restore** — export and import your workspace as a JSON file.
- **Share to import** — send text from another Android app into the import flow.
- **Local-first** — your workspace stays on your device unless you export or share it.

### Download
Get the latest install file from [Releases](../../releases). Test builds are available under **Actions → latest successful build → Artifacts**.

APK files use this naming format: `SysAdmin-Hub-v1.1.2-beta.apk`.

### Getting started
1. Install the APK (Android 7.0 / API 24 or newer).
2. Open SysAdmin Hub.
3. Add your first task, server, routine, or script.
4. Export a backup regularly and keep it somewhere safe.

The public edition starts with an empty workspace. It contains no private company infrastructure or personal records.

### Build from source
Requirements: JDK 17, Android SDK 35, Gradle 8.7.

```bash
gradle assembleDebug
```

GitHub Actions builds an APK on every push to `main`. Pushing a version tag such as `v1.0.0` creates a GitHub Release with the versioned APK attached.

### Privacy
The app is local-first and does not include analytics, advertising SDKs, account registration, or a remote sync service. Data is stored locally by the Android WebView.

**Keep backups private:** exported JSON files may contain sensitive infrastructure details.

### Contributing
Bug reports, feature ideas, and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

### License
MIT — see [LICENSE](LICENSE).


### Feedback & support / Обратная связь

- **Report a bug / Сообщить об ошибке:** [Open a bug report](../../issues/new?template=bug_report.yml).
- **Suggest a feature / Предложить улучшение:** [Request a feature](../../issues/new?template=feature_request.yml).
- **All feedback / Все обращения:** [GitHub Issues](../../issues).

Please do not post passwords, public IPs, private hostnames, screenshots with personal data, or exported workspace backups. / Не публикуйте пароли, публичные IP, внутренние имена серверов, личные данные на скриншотах и резервные копии приложения.

---

## Русский

**SysAdmin Hub** — рабочее пространство системного администратора на Android. Задачи, оборудование, регламенты, резервное копирование и скрипты собраны в одном приложении. Без регистрации, обязательного облака и привязки к конкретной компании.

### Что нового в 1.1.2 Beta
Создание задач с выбора проекта, настройка иконок проектов и устройств, компактные чек-листы, необязательная привязка оборудования и исправленный круг прогресса. Подробнее — [описание обновления](RELEASE-1.1.2-beta.md).

### Возможности
- **Задачи и проекты** — разделы, приоритеты, контроль прогресса и поиск по задачам.
- **Серверы и оборудование** — карточки серверов и сетевых устройств с характеристиками: процессор, ОЗУ, материнская плата, видеокарта, накопители, ОС, IP-адреса, службы и заметки.
- **Регламенты** — плановые и ручные процедуры обслуживания.
- **Скрипты** — библиотека PowerShell, CMD и других команд.
- **Резервное копирование** — экспорт и восстановление рабочего пространства в формате JSON.
- **Импорт через «Поделиться»** — передача текста из других Android-приложений.
- **Локальное хранение** — данные остаются на устройстве, пока пользователь сам не экспортирует или не отправит их.

### Скачать
Откройте раздел [Releases](../../releases) и скачайте последнюю версию APK. Тестовые сборки находятся в **Actions → последняя успешная сборка → Artifacts**.

Файл установки называется по единому формату: `SysAdmin-Hub-v1.1.2-beta.apk`.

### Начало работы
1. Установите APK (Android 7.0 / API 24 или новее).
2. Запустите SysAdmin Hub.
3. Добавьте свои задачи, серверы, регламенты или скрипты.
4. Периодически создавайте резервную копию и храните её в безопасном месте.

Публичная версия запускается с пустым рабочим пространством. В ней нет данных компании, личных записей или заранее заполненной инфраструктуры.

### Сборка из исходников
Понадобятся JDK 17, Android SDK 35 и Gradle 8.7.

```bash
gradle assembleDebug
```

GitHub Actions автоматически собирает APK после каждого обновления ветки `main`. Если отправить тег версии, например `v1.0.0`, GitHub создаст релиз и приложит к нему APK с названием версии.

### Конфиденциальность
Приложение работает локально: в нём нет аналитики, рекламных SDK, регистрации аккаунта или удалённой синхронизации. Данные хранятся локально в Android WebView.

**Важно:** резервные JSON-файлы могут содержать конфиденциальные сведения об инфраструктуре. Не публикуйте и не передавайте их посторонним.

### Обратная связь и поддержка

- **Сообщить об ошибке:** [Создать сообщение об ошибке](../../issues/new?template=bug_report.yml).
- **Предложить функцию:** [Предложить улучшение](../../issues/new?template=feature_request.yml).
- **Все обращения:** [Раздел Issues](../../issues).

Пожалуйста, не публикуйте пароли, публичные IP-адреса, внутренние имена серверов, скриншоты с личными данными и резервные копии рабочего пространства.

### Участие в проекте
Сообщения об ошибках, идеи и pull request приветствуются. Перед отправкой изменений ознакомьтесь с [CONTRIBUTING.md](CONTRIBUTING.md).

### Лицензия
MIT — подробности в файле [LICENSE](LICENSE).
