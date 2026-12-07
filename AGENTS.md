# whfin — контекст проекта

Личный финанс-трекер (Android native), замена ZenMoney. **Полная спека: [SPEC.md](SPEC.md)** — читать перед работой.
Основной язык общения — русский. Приоритеты: минимальный ручной ввод, спокойный продуктовый UI,
надёжная работа с GEL и Credo; следующие расширения — TBC, небольшой watch-only crypto MVP и BOG.

После каждой завершённой и проверенной итерации сразу коммитить, если пользователь явно не попросил иначе.

## Ключевые решения и правила

- Модель данных, импорт, категоризация, доли, UI ввода: [docs/agents/key-decisions.md](docs/agents/key-decisions.md)
  и [docs/adr/](docs/adr/) — не пересматривать без причины; читать перед изменениями там.
- Bank sign-in: «Запомнить вход» = зашифрованные **логин и пароль** через общий
  `BankCredentialStore`/`EncryptedBankCredentialStore`; без фоновых OTP, OTP и секреты не в
  backup/логи/SavedStateHandle. Контракт для новых банков: [docs/bank-authentication.md](docs/bank-authentication.md).

## Приватные тестовые данные

- Реальные выписки и SMS никогда не добавлять в репозиторий, документацию, previews или golden fixtures.
- Локальные выписки подключаются только явными переменными `WHFIN_REAL_STATEMENT` или
  `WHFIN_REAL_STATEMENTS_DIR`; публичные тесты используют синтетические IBAN, карты, имена и суммы.
- Скриншоты физического устройства и выгрузки базы — только вне репозитория или в ignored-папках.
- **Compose previews и любые fixtures в коде — только синтетика**: IBAN строго `GE00…`
  (checksum 00), карты `•0000`-стиль, выдуманные имена/мерчанты/суммы. Никогда не копировать
  значения из реальных файлов/скриншотов/имён файлов выписок (имя файла MyCredo содержит
  реальный IBAN!).
- Перед КАЖДЫМ коммитом обязателен `scripts/check-public-tree.sh`; он подключён как pre-commit hook
  (`.githooks/pre-commit`, активируется `git config core.hooksPath .githooks` — выполнить после
  каждого свежего клона). Коммит с непройденной проверкой не делать и не обходить `--no-verify`.
- Инцидент 2026-07-15: реальный IBAN попал в preview-фикстуры и опубликованную историю; история
  переписана `git filter-repo` + force-push. IBAN считать раскрытым.

## Сборка и окружение

JDK 17 (zulu), SDK `~/Library/Android/sdk`, пакет `dev.whekin.whfin`. Тесты: [docs/testing.md](docs/testing.md).
**Личный телефон — не тестовый стенд:** `connectedDebugAndroidTest` только когда единственное онлайн-устройство — одноразовый эмулятор; на телефоне никогда `adb uninstall`, `pm clear`, разрушительные миграции. Подробно: docs/testing.md.
Перед правкой Gradle/зависимостей — [docs/agents/stack.md](docs/agents/stack.md) (built-in Kotlin, material3 мимо BOM).

## Статус

Журнал этапов и открытые задачи — [docs/STATUS.md](docs/STATUS.md) (открытые: `grep -n '^- \[ \]' docs/STATUS.md`).
После каждого этапа добавлять запись **в начало** STATUS.md, не сюда.

## Agent skills

Issues — GitHub `whekin/whfin`. Tracker, triage-лейблы, domain docs (`CONTEXT.md`, `docs/adr/`):
[docs/agents/](docs/agents/). UI: skill `whfin-ui-design`.
