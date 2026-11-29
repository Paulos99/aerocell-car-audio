# План: зафиксировать текущее состояние, не меняя стенд

**Branch**: `000-current-state` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: ретроспектива `Paulos99/aerocell-car-audio` на `feature/main-menu` (`a3a4d74`). План описывает, как устроены приложение и облако и что добавлено вокруг кода. Реализации продукта в этом плане нет.

## Summary

Стенд уже собран: Kotlin, Compose, один модуль `:app`. Эта ветка добавляет Spec Kit (`.specify/`, скиллы `.cursor/skills/speckit-*`), конституцию, ретро-спеку и граф Graphify (`graphify-out/`). `specify init --here --force --integration cursor-agent` прогнан на чистом дереве. `git diff` по уже отслеживаемым файлам после init был пуст: README, `app/`, Gradle, `tools/`, `docs/`, `function/` не переписывались.

## Technical Context

**Language/Version**: Kotlin 2.0.21, Java 17, Android Gradle Plugin 8.7.3, Gradle 8.13. Compose BOM 2024.10.01.

**Primary Dependencies**: AndroidX, Material3, OkHttp 4.12, WorkManager 2.9, Media3 ExoPlayer 1.4.1, NanoHTTPD 2.3.1, ZXing 3.5.3. Функция: boto3 / botocore 1.35.99.

**Storage**: на планшете `files/content` (манифест, медиа, APK), `files/update-log.txt`, каталог своего трека. В облаке бакет `aerocell-stand` (Yandex Object Storage, `storage.yandexcloud.net`, регион `ru-central1`).

**Testing**: JUnit 4, `app/src/test`, без Android-рантайма для чистых правил (навигация, манифест, политика обновления, домены, свой трек, математика сцены). Команды: `./gradlew testDebugUnitTest`, `./gradlew assembleDebug`.

**Target Platform**: ландшафтный планшет, Redmi Pad 2, HyperOS. `minSdk` 26, `targetSdk` 34. Киоск: device owner + lock task.

**Project Type**: одно Android-приложение и одна облачная функция рядом в том же репозитории.

**Performance Goals**: отдельных числовых SLO в коде нет. Волна визуализатора берёт до 512 отсчётов, захват на максимальной частоте Visualizer. Пружина меню около 350-400 мс.

**Constraints**: не менять логику стенда в этой ветке. Не коммитить секреты и не публиковать APK. Не сливать без явного «да» Павла.

**Scale/Scope**: один экран-киоск, три встроенных трека, два веб-окна, один бакет, одна функция загрузки.

## Constitution Check

- I. Код остаётся в GitHub. Запрос открыт и не слит.
- II. Новые файлы не содержат значений секретов. В граф и в git не кладём `upload-cloud.properties`, keystore, `.env`.
- III. База запроса: `feature/main-menu`, не `main`.
- Принципы IV, V, VI, VII, VIII и IX не нарушены: плеер, баланс, киоск, манифест, сборка и белый список доменов не редактировались.
- Общие правила с 1 по 11 перенесены в конституцию проекта.

## Модули приложения

```text
app/src/main/java/com/aerocell/stand/
  MainActivity, StandApplication, StandViewModel   сцена и состояние
  nav/AppScreen.kt                                 меню и сравнение, без Android
  ui/                                              Compose: меню, сцена, простой, сайт, служебное меню, загрузка
  audio/StandPlayer.kt                             MediaPlayer, баланс L/R, Visualizer
  viz/                                             волна и математика сцены
  update/                                          манифест, кэш, WorkManager, установка APK, журнал, политика
  kiosk/                                           device owner, lock task, подъём после замены пакета
  upload/                                          облачный и локальный транспорт своего трека
  web/WebLinks.kt                                  ссылки и белый список доменов
  wifi/WifiController.kt                           сети из служебного меню
  onboarding/                                      подсказка и помощь
```

`StandViewModel` держит состояние экрана и зовёт плеер, репозиторий контента, киоск и загрузку. Чистые правила (переходы, разбор манифеста, когда ставить обновление, домены) вынесены из Android и покрыты тестами.

## Облако

```text
бакет aerocell-stand
  manifest.json          публичный, Cache-Control короткий (скрипт ставит max-age=60)
  audio/  video/  apk/   файлы по прямым ссылкам из манифеста
  uploads/               свой трек посетителя, жизненный цикл 1 сутки
  u/index.html           страница QR, если её выложили отдельно

функция aerocell-upload
  исходник в репозитории: function/index.py, function/page.html
  окружение функции (имена, без значений): AWS_ACCESS_KEY_ID,
  AWS_SECRET_ACCESS_KEY, STAND_SECRET, BUCKET, ENDPOINT
  скрипт постановки: tools/deploy_upload_function.sh
  имя секрета Lockbox в скрипте: aerocell-upload-secrets

публикация контента: tools/publish_content.py
  читает ключи из файла вне репозитория (--env-file или AEROCELL_S3_ENV)
  считает sha256, поднимает contentVersion, заливает объекты и manifest.json
```

Действия функции в этом дереве: `session` (только с секретом стенда), `upload-url`, `complete`, `status`, `download-url`, `delete`, `health`. Разбора `action=progress` в `function/index.py` нет. Приложение его уже читает. Это часть долга «код функции старше выкладки», см. [tasks.md](tasks.md).

Поля манифеста, которые понимает `ContentManifestParser`: `manifestVersion`, `contentVersion`, `publishedAt`, `minAppVersionCode`, `apk`, `files[]`, `config.location`, `config.idle`, `config.update`, `config.ownTrack`, `config.links`. Файл в `files[]`: `id`, `type`, `role`, `title`, `genre`, `url`, `sha256`, `size`.

## Граф

Сборка в этой ветке: `graphify extract . --code-only`. Ключа LLM нет, семантический проход по markdown, PDF и картинкам не делался. `.graphifyignore` отсекает сборку, APK, mp3, картинки, PDF, секреты, `.specify/`, `.cursor/`, `specs/` и кэш графа, чтобы узлы Spec Kit не забивали граф приложения.

Повтор после крупных правок кода: `graphify extract . --code-only` или `graphify update .`.

В git входят `GRAPH_REPORT.md`, `graph.json`, `graph.html` и маленький маркер сборки, если в нём нет абсолютного пути машины. Каталог `graphify-out/cache/` и файл с абсолютным путём машины не коммитятся.

## Что сознательно не делалось

- Не запускался `/speckit-implement` по долгам.
- Не менялись Kotlin, Gradle, функция, скрипты публикации и провижининга.
- Не публиковался APK и не вызывался `deploy_upload_function.sh`.
- Не ставился git-hook Graphify.
- Запрос не слит.

## Долги

Открытый список: [tasks.md](tasks.md). Это реестр, не очередь реализации. Пункты без новой спеки не выполнять.
