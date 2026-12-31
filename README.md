# Домашнее задание к занятию 11 «TeamCity»

[Репозиторий приложения](https://github.com/brg171171/example-teamcity) · [Ветка feature/add_reply](https://github.com/brg171171/example-teamcity/tree/feature/add_reply) · [Конфигурация TeamCity](https://github.com/brg171171/example-teamcity/blob/master/.teamcity/settings.kts)

**Статус:** стенд развёрнут, агент авторизован, Nexus установлен. TeamCity автоматически собрал ветку feature/add_reply. После Merge в master проверено сохранение JAR в TeamCity. Отдельная проверка публикации в Nexus ещё не завершена.

## Результаты TeamCity

Проект `Example Teamcity`, конфигурация `ExampleTeamcity_Build`, агент `tc11-agent`. Autodetect нашёл Maven, файл `pom.xml` и цели `clean test`. Ниже приведены результаты из интерфейса TeamCity, а не локальных запусков.

| № | Ветка и запуск | Цели Maven | Результат | Вкладка Artifacts |
|---|---|---|---|---|
| 1 | master, вручную после Autodetect | clean test | Success, 6 тестов | 0 B |
| 2 | feature/add_reply, Git, [682bb84](https://github.com/brg171171/example-teamcity/commit/682bb84753ed9a1259ccbcc48bdea576c4b288b5) | clean test | Success, 6 тестов | Упаковка не запускалась |
| 3 | master, Git, [Merge d46b03c](https://github.com/brg171171/example-teamcity/commit/d46b03c99231415c5dd43b5226931ab2907a631c) | clean test | Success, 6 тестов | 0 B |
| 4 | master, повторная проверка | clean package | Success, 6 тестов | `artifacts/plaindoll-0.0.3-SNAPSHOT.jar`, 3,19 КБ |
| 7 | master, после подключения DSL | clean deploy | Не стартовала: TeamCity не нашёл предопределённый файл settings.xml | Публикация не выполнялась |

Для проверки № 4 в интерфейсе изменены и фаза Maven, и правило публикации. Фаза test сама по себе не создавала JAR. Сборка № 4 подтверждает сохранение JAR в TeamCity, но не отправку в Nexus. В таблице приведены контрольные запуски, а не вся история.

## Стенд в Yandex Cloud

| ВМ | vCPU | ОЗУ | Диск | Назначение |
|---|---:|---:|---|---|
| tc11-server | 4 | 4 ГиБ | 50 ГиБ HDD | TeamCity 2026.3.1, Container Solution, `jetbrains/teamcity-server` |
| tc11-agent | 2 | 4 ГиБ | 30 ГиБ HDD | Ubuntu 22.04, Docker, `jetbrains/teamcity-agent` |
| tc11-nexus | 2 | 4 ГиБ | 20 ГиБ SSD | Ubuntu 22.04, Nexus Repository 3.14.0-04 |

Все три ВМ запущены в одной подсети. Доступ извне ограничен адресом администратора. На сервере выбрана встроенная HSQLDB для учебной установки. Каталог данных TeamCity вынесен в Docker-том.

Для второго Container Solution требовалось 50 ГиБ, а свободная квота HDD составляла 30 ГиБ. Поэтому агент запущен из того же образа JetBrains в Docker на Ubuntu через cloud-init. Переменная `SERVER_URL` указывает на внутренний адрес сервера и порт 8111.

Для Nexus использован [playbook Нетологии](https://github.com/netology-code/mnt-homeworks/tree/cf7c37bb2bd4d8f01b526f54b088545b63d98551/09-ci-05-teamcity/infrastructure). Для Ubuntu пакет Java заменён на `openjdk-8-jdk-headless`, добавлена проверка SHA-256 архива и настроен локальный inventory. Результат из журнала последовательного порта ВМ:

```text
TASK [Wait for Nexus port if started]
PLAY RECAP
localhost : ok=17 changed=15 unreachable=0 failed=0 skipped=2 rescued=0 ignored=0
```

Этот результат подтверждает установку и доступность порта, но не публикацию Maven-артефакта.

## Логика сборки

В [Kotlin DSL](https://github.com/brg171171/example-teamcity/blob/master/.teamcity/settings.kts) основной веткой назначена `refs/heads/master`. VCS-триггер отслеживает изменения во всех ветках. Два шага Maven используют взаимоисключающие условия:

| Ветка | teamcity.build.branch.is_default | Команда | Ожидаемый результат |
|---|---|---|---|
| master | true | `mvn clean deploy` | Тесты, упаковка и отправка JAR и POM в Nexus |
| Остальные, включая feature/add_reply | false | `mvn clean test` | Только тесты, без публикации |

После сборки № 4 включена синхронизация Versioned Settings из Git в TeamCity. Для компиляции DSL на сервере добавлен [отдельный Maven POM](https://github.com/brg171171/example-teamcity/blob/master/.teamcity/pom.xml). На ревизии [7bb5bd8](https://github.com/brg171171/example-teamcity/commit/7bb5bd8ff2ce06d2d35ebfc9a4af239b1de63e68) TeamCity подтвердил применение настроек: `Changes from VCS are applied to project settings`. В конфигурации Build проверены оба шага и их условия, один триггер и три параметра. Сборки № 1–4 выполнялись до этого импорта.

В [pom.xml](https://github.com/brg171171/example-teamcity/blob/master/pom.xml) указан URL форка. Для повторных сборок выбрана версия `0.0.3-SNAPSHOT`, поэтому Maven использует `maven-snapshots`. Для релизных версий настроен `maven-releases`.

После исправления версии DSL на `2026.3` TeamCity применил [новую ревизию 6ba96a2](https://github.com/brg171171/example-teamcity/commit/6ba96a2). В General после импорта подтверждено правило `target/plaindoll-*.jar => artifacts`.

Оба репозитория имеют идентификатор `nexus`, совпадающий с идентификатором сервера в [settings.xml](https://github.com/brg171171/example-teamcity/blob/master/ci/settings.xml). Для подключения необходимо загрузить файл под именем `settings.xml` в [Project Settings → Maven Settings](https://www.jetbrains.com/help/teamcity/maven.html) и задать параметры окружения:

- `env.NEXUS_URL` — базовый URL Nexus без завершающего слеша;
- `env.NEXUS_USER` — пользователь публикации;
- `env.NEXUS_PASSWORD` — параметр типа Password, значение не хранится в Git.

DSL получает эти параметры из контекста проекта: `nexus.url`, `nexus.user`, `nexus.password.ref`. Последний должен содержать только ссылку на защищённое значение из Versioned Settings → Tokens, а не сам пароль. Файл настроек Maven и защищённое значение подключаются на стороне TeamCity.

## Изменение приложения

В [Welcomer.java](https://github.com/brg171171/example-teamcity/blob/master/src/main/java/plaindoll/Welcomer.java) добавлен метод:

```java
public String sayReply() {
    return "The gate is open, hunter. Come in.";
}
```

В [WelcomerTest.java](https://github.com/brg171171/example-teamcity/blob/master/src/test/java/plaindoll/WelcomerTest.java) добавлена отдельная проверка результата нового метода. Границы слова исключают ложное совпадение, например с `hunters`:

```java
@Test
public void replyContainsHunter() {
    String reply = welcomer.sayReply();
    assertTrue("Expected the word hunter in: " + reply,
            Pattern.compile("\\bhunter\\b").matcher(reply).find());
}
```

[Изменение в feature/add_reply](https://github.com/brg171171/example-teamcity/commit/a34c5ed83f527aa39235df3f616c62c4d30c5683) включено в master [отдельным merge-коммитом](https://github.com/brg171171/example-teamcity/commit/fa1ecf05ca5c48b4650a3c108bc4cd446ffbb8ec).

## Публикация JAR

В [конфигурации на момент слияния](https://github.com/brg171171/example-teamcity/blob/fa1ecf05ca5c48b4650a3c108bc4cd446ffbb8ec/.teamcity/settings.kts) не было правила публикации в TeamCity. Отправка в Nexus и сохранение файла на вкладке Artifacts — разные операции. [Следующим коммитом](https://github.com/brg171171/example-teamcity/commit/7ab14d7d4bf18dcfdfbf4dee290fd4c153e74ff8) добавлено правило:

```text
target/plaindoll-*.jar => artifacts
```

Маска выбирает основной JAR и исключает резервную копию с префиксом `original-`. Ожидаемый путь в TeamCity: `artifacts/plaindoll-0.0.3-SNAPSHOT.jar`.

## Результаты локальной проверки

| Проверка | Результат |
|---|---|
| Исходный master, clean test | 5 тестов, 0 ошибок |
| feature/add_reply, clean test | 6 тестов, 0 ошибок |
| master после Merge, clean deploy | 6 тестов, JAR и POM опубликованы в файловый репозиторий |
| Повторный clean deploy | Создан новый SNAPSHOT; в JAR проверены классы HelloPlayer и Welcomer |

Команды для воспроизведения без доступа к Nexus из корня форка:

```bash
mvn -B clean test
repo="$(mktemp -d)"
mvn -B -s ci/settings.xml "-Dnexus.url=file://$repo" clean deploy
jar tf target/plaindoll-*.jar
find "$repo" -name '*.jar'
```

```text
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Проверка на стенде

Локальная проверка не подтверждает работу TeamCity и Nexus. Для завершения задания нужны результаты следующих проверок:

- [x] Запуск сервера и авторизация агента, установка Nexus учебным playbook.
- [x] Autodetect Maven и первая сборка master в TeamCity.
- [ ] Появление `org.netology:plaindoll:0.0.3-SNAPSHOT` в Nexus.
- [x] Автоматическая сборка feature/add_reply после push без шага deploy.
- [x] Сравнение вкладки Artifacts двух сборок master до и после добавления правила.
- [x] Импорт Versioned Settings и сверка шагов, условий, количества триггеров и параметров с Git.
- [ ] Контрольный запуск clean deploy с подключёнными настройками Maven и проверка JAR в Nexus.
