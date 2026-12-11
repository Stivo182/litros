![](img/litros-logo-horizontal.png)

<h1 align="center">Litros<br>Library Tracker for OneScript</br></h1>

<p align="center">
<a href="https://github.com/alei1180/litros/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/alei1180/litros?style=badge"></a>
<a href="https://github.com/alei1180/litros/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues-raw/alei1180/litros?style=badge"></a>
<a href="https://github.com/alei1180/litros/releases/latest"><img alt="Last release" src="https://img.shields.io/github/v/release/alei1180/litros?include_prereleases&label=last%20release&style=badge"></a>
<a href="https://sonar.openbsl.ru/dashboard?id=litros"><img alt="SonarQube: quality gate" src="https://sonar.openbsl.ru/api/project_badges/measure?project=litros&metric=alert_status&token=sqb_174d3352e142da6217583afe4bfbd7af29ee137d"></a>
<a href="https://sonar.openbsl.ru/dashboard?id=litros"><img alt="SonarQube: coverage" src="https://sonar.openbsl.ru/api/project_badges/measure?project=litros&metric=coverage&token=sqb_174d3352e142da6217583afe4bfbd7af29ee137d"></a>
<a href="https://litrosbadges.ru/package/litros"><img src="https://litrosbadges.ru/package/litros.svg" alt="Used by"></a>
</p>

## Назначение

`Litros` - трэкер библиотек `OneScript` на `GitHub`:

- Показывает информацию об использовании библиотеки (пакета) в других проектах `OneScript` на `GitHub`
- Генерирует бэйджик о количестве использований для вставки в `markdown` файлы

## Сайт

[litrosbadges.ru](https://litrosbadges.ru/)
![litrosbadges.ru](img/litrosbadges-sample.png)

## Установка

```shell
opm install litros
```

Требуется OneScript 2.2.0 или новее.

> **Ограничение совместимости:** приложение не поддерживает macOS на процессорах ARM (Apple Silicon),
> поскольку используемая SQLite-зависимость не содержит нативной библиотеки для `osx-arm64`.

## Использование

Для работы библиотеки `litros` требуется [сгенерировать](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) персональный токен доступа GitHub (Personal Access Token) с областью прав `public_repo` (только чтение публичных репозиториев).

## Библиотека

### OneScript

```bsl
#Использовать litros

Сканер = Новый СканерИспользованийПакета("ТокенГитхаб");
РезультатПоиска = Сканер.НайтиРепозитории("ИмяПакета"); // Имя пакета, которое определено через инструкцию #Использовать
```

### OneScript + [Autumn](https://github.com/autumn-library/autumn)

Передайте `GitHub` токен одним из двух способов:

- через переменную окружения `litros.github.Токен=ВАШ-ТОКЕН`
- или в файл `autumn-properties.json` (создайте его в корне проекта, если отсутствует):

```json
{
    "litros": {
        "github": {
            "Токен": "ВАШ-ТОКЕН"
        }
    }
}
```

#### Пример использования в коде

```bsl
#Использовать litros

&Пластилин 
Перем СканерИспользованийПакета;

&Желудь
Процедура ПриСозданииОбъекта()

КонецПроцедуры

Процедура ПолезнаяНагрузка() Экспорт
    РезультатПоиска = СканерИспользованийПакета.НайтиРепозитории("ИмяПакета"); // Имя пакета, которое определено через инструкцию #Использовать
КонецПроцедуры
```

## Публичный интерфейс

### Класс СканерИспользованийПакета

#### НайтиРепозитории

```bsl
// Выполняет поиск репозиториев GitHub, в исходном коде которых
// обнаружено подключение указанного пакета OneScript.
//
// Параметры:
//   ИмяПакета - Строка - Имя анализируемого пакета
//
// Возвращаемое значение:
//   Структура - Результат выполнения поиска со следующими полями:
//     * Данные - Массив из Структура - Список уникальных репозиториев, в которых найдено использование пакета:
//       ** Идентификатор - Строка - Глобальный идентификатор GitHub
//       ** URL           - Строка - URL репозитория
//       ** ПолноеИмя     - Строка - Полное имя репозитория (owner/name)
//       ** Владелец      - Строка - Логин владельца
//       ** ЭтоФорк       - Булево - Признак форка
//     * Успех     - Булево - Признак отсутствия ошибок при выполнении запроса к GitHub API.
//     * Завершено - Булево - Признак полного завершения поиска.
//                            Ложь означает, что поиск временно приостановлен и будет продолжен
//                            при следующем вызове метода.
//     * Сообщение - Строка - Диагностическое сообщение.
Функция НайтиРепозитории(ИмяПакета) Экспорт
```
## web приложение

### 1. Подготовка каталога

Создайте отдельную папку для web-приложения

### 2. Настройка конфигурации

Внутри созданной папки создайте файл настроек `autumn-properties.json`:

```json
{
    "litros": {
        "github": {
            "Токен": "ВАШ-ТОКЕН"
        },
        "ИнтервалОбработкиОчереди": 60,
        "ИнтервалПроверкиАктуальности": 300,
        "СрокАктуальностиПакета": 86400,
        "СрокАктуальностиРепозитория": 604800
    }
}
```

Токен `GitHub` можно передать и через переменную окружения: `litros.github.Токен=ВАШ-ТОКЕН`.

### 3. Запуск приложения

Перейдите в каталог приложения и выполните команду:

```shell
litros run -p 3333
```

**Параметры запуска:**
* `-p` или `--port` - порт, на котором будет запущено приложение

### 4. Доступ к приложению

После запуска web приложение будет доступно по адресу:
`http://127.0.0.1:3333`
