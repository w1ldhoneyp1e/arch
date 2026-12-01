# Logical View — общая архитектура

![Общая архитектура](01-logical.svg)

На схеме показаны все модули и внешние зависимости, без повторения каждой связи с API и всех межмодульных стрелок. Группы — для чтения, не отдельные сервисы. Ниже сохранены существенные связи (использование возможностей, включая передачу результатов; не граф импортов).

| Модуль | Взаимодействует с | Назначение |
|---|---|---|
| Pet Search | Moderation, Media, Rewards, Funding Campaigns, AI Matching, Messaging, Notifications | Публикация, фотографии, финансирование, индексация, связь участников, уведомления |
| Search Activity | Pet Search, Geo Search, Notifications | Проверка состояния поиска, геоданные и уведомления |
| Geo Search | Pet Search, Search Activity | Пространственные запросы по объявлениям и наблюдениям |
| AI Matching | Pet Search, Media, Geo Search, Notifications; ML Inference, Vector Storage | Профили, фотографии для индексации, географические признаки, совпадения и эмбеддинги |
| Messaging | Notifications | Уведомления о сообщениях |
| Rewards | Funding Campaigns, Notifications; Payment Provider | Учёт резервов, выплаты и их результаты |
| Advertising | Funding Campaigns | Связь рекламы и акций финансирования |
| Media | Object Storage | Хранение фотографий |
| Notifications | Email Provider | Доставка писем |

Контракты не допускают прямой записи в чужие данные. Связь AI → Pet Search и Pet Search → AI означает чтение профиля и постановку задания, а не циклические синхронные вызовы. Подробные взаимодействия показаны в Process View и [фрагменте AI Matching](02-ai-logical.md).
