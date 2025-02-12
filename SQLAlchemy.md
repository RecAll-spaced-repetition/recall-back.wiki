# Overview

## Документация по работе с соединениями

- https://django.fun/docs/sqlalchemy/2.0/core/connections/
- https://django.fun/docs/sqlalchemy/2.0/core/pooling/

## Функция `relationship`

Импортирование - `from sqlalchemy.orm import relationship`.

Чтобы указать имя (поле) связанного класса, которое будет синхронизировано с текущим классом (синхронизация таблиц БД между собой), можно использовать два параметра `backref` и `back_populates`. Документация SQLAlchemy говорит, что предпочтительнее использовать `back_populates`. Также ожидается, что поле связанного класса тоже будет ссылаться на текущий класс (симметричная ссылка, A <- B и A -> B).

Насколько я понял `backref` - это неявное использование симметричных ссылок `back_populates`. Вся явное лучше неявного.

[Пример использования](https://github.com/FIT-2024-RecALL/recall-back/blob/connect-orm/sql_app/models.py) на ветке `connect-orm`.
