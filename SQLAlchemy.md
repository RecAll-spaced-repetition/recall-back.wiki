# Overview

Fish

## Функция `relationship`

Импортирование - `from sqlalchemy.orm import relationship`.

Чтобы указать имя (поле) в связанного класса, которое будет синхронизировано с текущим классом (синхронизация таблиц БД между собой), можно использовать два параметра `backref` и `back_populates`. Документация SQLAlchemy говорит, что предпочтительнее использовать `back_populates`. Также ожидается, что поле связанного класса тоже будет ссылаться на текущий класс (симметричная ссылка, A <- B и A -> B). 

[Пример использования](https://github.com/FIT-2024-RecALL/recall-back/blob/connect-orm/sql_app/models.py) на ветке `connect-orm`.
