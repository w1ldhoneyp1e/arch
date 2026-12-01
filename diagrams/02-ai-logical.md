# Logical View — AI Matching

```mermaid
flowchart TB
    subgraph B[Модульный монолит]
        direction TB
        PS[Pet Search — профили питомцев] -->|Задание индексации| AI[AI Matching]
        AI -->|Профили и объявления| PS
        AI -->|Фото| ME[Media]
        AI -->|Географические признаки| GS[Geo Search]
        AI -->|Вероятное совпадение| N[Notifications]
    end
    AI -->|Изображение| ML[ML Inference — предобученная модель]
    ML -->|Вектор и версия| AI
    AI <-->|Векторы и поиск| VS[(Vector Storage)]
    N --> E[Email provider]
```

AI Matching управляет индексацией и поиском; ML Inference не знает о бизнес-сущностях. Индекс содержит всех зарегистрированных питомцев с готовыми эмбеддингами. Отдельное физическое размещение инференса см. в Deployment View. Это основа согласованной диаграммы для четвёртого слайда.
