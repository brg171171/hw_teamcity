# Домашнее задание к занятию 11 «TeamCity»

[Репозиторий приложения](https://github.com/brg171171/example-teamcity) · [Ветка feature/add_reply](https://github.com/brg171171/example-teamcity/tree/feature/add_reply) · [Конфигурация TeamCity](https://github.com/brg171171/example-teamcity/blob/master/.teamcity/settings.kts)

**Статус:** код объединён в master, сборка и тесты проверены локально. Облачная часть пока не подтверждена.

## Логика сборки

В [Kotlin DSL](https://github.com/brg171171/example-teamcity/blob/master/.teamcity/settings.kts) основной веткой назначена `refs/heads/master`. VCS-триггер отслеживает изменения во всех ветках. Два шага Maven используют взаимоисключающие условия:

| Ветка | teamcity.build.branch.is_default | Команда | Ожидаемый результат |
|---|---|---|---|
| master | true | `mvn clean deploy` | Тесты, упаковка и отправка JAR и POM в Nexus |
| Остальные, включая feature/add_reply | false | `mvn clean test` | Только тесты, без публикации |

В [pom.xml](https://github.com/brg171171/example-teamcity/blob/master/pom.xml) указан URL форка. Для повторных сборок выбрана версия `0.0.3-SNAPSHOT`, поэтому Maven использует `maven-snapshots`. Для релизных версий настроен `maven-releases`.

Оба репозитория имеют идентификатор `nexus`, совпадающий с идентификатором сервера в [settings.xml](https://github.com/brg171171/example-teamcity/blob/master/ci/settings.xml). Для подключения необходимо загрузить файл под именем `settings.xml` в [Project Settings → Maven Settings](https://www.jetbrains.com/help/teamcity/maven.html) и задать параметры окружения:

- `env.NEXUS_URL` — базовый URL Nexus без завершающего слеша;
- `env.NEXUS_USER` — пользователь публикации;
- `env.NEXUS_PASSWORD` — параметр типа Password, значение не хранится в Git.

## Изменение приложения

В [Welcomer.java](https://github.com/brg171171/example-teamcity/blob/master/src/main/java/plaindoll/Welcomer.java) добавлен метод:

```java
public String sayReply() {
    return "The gate is open, hunter. Come in.";
}
```

В [WelcomerTest.java](https://github.com/brg171171/example-teamcity/blob/master/src/test/java/plaindoll/WelcomerTest.java) добавлена отдельная проверка результата нового метода:

```java
@Test
public void replyContainsHunter() {
    assertThat(welcomer.sayReply(), containsString("hunter"));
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

- [ ] Запуск сервера и авторизация агента, установка Nexus [учебным playbook](https://github.com/netology-code/mnt-homeworks/tree/MNT-video/09-ci-05-teamcity/infrastructure).
- [ ] Autodetect Maven и первая сборка master в TeamCity.
- [ ] Появление `org.netology:plaindoll:0.0.3-SNAPSHOT` в Nexus.
- [ ] Автоматическая сборка feature/add_reply после push без шага deploy.
- [ ] Сравнение вкладки Artifacts двух сборок master до и после добавления правила.
- [ ] Сверка Versioned Settings с конфигурацией в Git.
