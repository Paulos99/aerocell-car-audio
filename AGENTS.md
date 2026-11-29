# Агенты в репозитории стенда AEROCELL

Киоск сравнения автозвука, пакет `com.aerocell.stand`, планшет Redmi Pad 2. Код продукта только здесь: https://github.com/Paulos99/aerocell-car-audio

Общие правила команды: `Paulos99/grokbot-handover`, файл `AGENTS.md` и конституция `.specify/memory/constitution.md`. В этом проекте те же принципы и правила стенда записаны в `.specify/memory/constitution.md`.

Пишите Павлу по-русски. Слияние и публикация APK только после его явного «да».

## Перед задачей

1. Прочитать `graphify-out/GRAPH_REPORT.md`.
2. Прочитать `specs/000-current-state/spec.md` и спеку той фичи, которую берёте в работу.
3. Для вопроса по коду смотреть граф: `graphify query`, `graphify path`, `graphify explain` (правило `.cursor/rules/graphify.mdc`, когда оно установлено).

## Новая работа

Только так, по шагам, каждый шаг смотреть перед следующим:

`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`

`specs/000-current-state/tasks.md` реестр долгов, не очередь на implement. Секрет стенда, политику бакета, функцию и манифест без отдельной спеки не менять.

## После крупных правок кода

Пересобрать граф из корня, без ключа модели:

```bash
graphify extract . --code-only
```

Либо `graphify update .`, если граф уже есть. Семантика markdown, PDF и картинок без ключа LLM не строится. Ключ в репозиторий не подставлять.

## Секреты

В git, в бакет, в APK и в чат не попадают значения ключей, паролей, токенов и секрета стенда. Их место: Yandex Cloud Lockbox. В коде и в отчёте только имена переменных: `UPLOAD_STAND_SECRET`, `STAND_SECRET`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`. Файлы `upload-cloud.properties`, `keystore.properties`, `*.jks` уже в `.gitignore`.

Не печатать содержимое APK, Lockbox и файлов с ключами, даже «чтобы проверить».

## Сборка

```bash
./gradlew testDebugUnitTest assembleDebug
```

JDK 17, SDK 34. Логику приложения инфраструктурные правки (спеки, граф, правила агента) не меняют. `main` закрыт, запросы только. База текущей работы стенда: `feature/main-menu`.

Три встроенных трека обязаны играть без сети. Левый канал на стенде: короб AEROCELL, правый: без обработки. Киоск (lock task) обязан пережить обновление. Окно сайта только для `stp-russia.ru`, `stplus.ru` и их поддоменов и для домена калькулятора.

## Граф и Spec Kit

- Конституция: `.specify/memory/constitution.md`
- Скиллы Spec Kit: `.cursor/skills/speckit-*/SKILL.md`
- Скилл Graphify: `.cursor/skills/graphify/SKILL.md` (официальный файл из пакета `graphifyy`, рядом `references/`)
