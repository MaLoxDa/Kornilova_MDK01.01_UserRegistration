# Kornilova MDK 01.01 — работа 5: база данных «РазработкаПО»

Учебная работа по МДК 01.01 «Разработка программных модулей».

База данных для IT-компании: клиенты, договоры, проекты, технические задания,
программные продукты, сотрудники, сметы, налоговые отчисления и отчётность.

## Схема

```
Role       RoleID, Name, Description
Position   PositionID, Name

Employee   EmployeeID, Surname, FirstName, Patronymic, PositionID -> Position,
           HireDate, Salary, Phone, Email

User       UserID, Login, Password, RoleID -> Role, EmployeeID -> Employee, CreatedDate

Client, Contract, Project, TechnicalTask, SoftwareProduct,
ProjectAssignment, Estimate, TaxPayment, Reporting
```

ФИО сотрудника хранится тремя полями (`Surname`, `FirstName`, `Patronymic`),
роли и должности вынесены в справочники `Role` и `Position`.
Данные не дублируются, связи обеспечены внешними ключами.

## Файлы

```
Database/install.sql          создание базы: таблицы, связи, справочники, демо-данные
Database/demo_queries.sql     7 запросов для показа структуры
Database/schema.sql           только структура таблиц
Database/migration_v2.sql     приведение старой схемы к текущей (Role, Position, ФИО)
```

## Как запустить

1. Открыть `Database/install.sql` в SQL Server Management Studio и выполнить (F5).
   Скрипт создаст базу `РазработкаПО` с 13 таблицами и демо-данными.
2. Открыть `Database/demo_queries.sql` и выполнить (F5) — запросы показывают
   справочники, связи и вычисления по данным.

Скрипт при каждом запуске удаляет базу и создаёт её заново.

## Почему скрипт, а не файл .mdf

Файл `.mdf` привязан к версии SQL Server и к правам на файловую систему, поэтому
на другом компьютере он обычно не прикрепляется. Скрипт создаёт базу с нуля
на любом сервере и от версии не зависит.
