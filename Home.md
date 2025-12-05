# Инструкция по структуре БД для работы с отзывами и вопросами

Гайд по таблицам, которые хранят инфу об отзывах и вопросах с маркетплейсов.


upd 03.12.2025 - добавлена колонка admin_rating

upd 05.12.2025 - добавлены колонки isAbleSupplierFeedbackValuation, supplierFeedbackValuation

---

## 📋 Таблица `feedbacks` (Отзывы)

Здесь живут все отзывы с маркетплейса.

### Поля от WB (приходят извне)

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | varchar(50) | Уникальный ID отзыва на стороне маркетплейса |
| `text` | text | Комментарий пользователя |
| `pros` | text | Плюсы товара |
| `cons` | text | Минусы товара |
| `productValuation`* | int | Оценка товара (1-5) |
| `createdDate`* | datetime | Дата написания отзыва |
| `productName`* | varchar(255) | Название товара |
| `nmId`* | int | Артикул товара |
| `username` | varchar(255) | Имя клиента |
| `brandName`* | varchar(25) | Название бренда |
| `lastOrderCreatedAt` | datetime | Дата покупки |
| `subjectName` | varchar(25) | Категория товара (пока не заполняется, можно включить) |
| `isAbleSupplierFeedbackValuation`* | tinyint(1) | Можно ли отправить жалобу на отзыв (так можно определить отклонена ли жалоба) |
| `supplierFeedbackValuation`* | int | Если подавалась жалоба, то здесь указана наша причина жалобы |

> **Обозначение:** `*` = обязательное поле, всегда приходит и не может быть NULL

### Наши внутренние поля

| Поле | Тип | Описание |
|------|-----|----------|
| `in_processing` | tinyint(1) | Ожидает ли ответ отправки в API |
| `enrollDate`* | timestamp | Когда отзыв пришёл в наш API |
| `marketplace`* | enum('wb_zeon', 'wb_yaraton', 'wb_offele', 'wb_robophone) | Название площадки |
| `was_sent` | tinyint(1) | Ответ/жалоба отправлены |
| `send_at` | datetime | Дата отправки ответа/жалобы в API |
| `was_edit` | tinyint(1) | Ответ был отредактирован после отправки |
| `send_at_after_edited` | datetime | Дата отправки отредактированного ответа |
| `was_reported` | tinyint(1) | ⚠️ **C 8 декабря не используется** (метод жалоб отключается с 8 декабря 2025) |
| `enrollDate_after_reported` | timestamp | Когда отзыв вернулся после отклонённой жалобы |
| `send_at_after_reported` | datetime | Дата отправки ответа после возврата жалобы |

---

## 💬 Таблица `review_responses` (Ответы на отзывы)

Тут хранятся все ответы операторов на отзывы.

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | int | AUTO_INCREMENT, первичный ключ |
| `feedback_id`* | FK → `feedbacks.id` | Связь с отзывом (foreign key) |
| `response_text`* | mediumtext | Текст ответа оператора |
| `created_at`* | datetime | Дата создания ответа |
| `sent_at` | datetime | Дата отправки в API |
| `status`* | enum('pending', 'sent', 'not_found_wb') | `pending` (ждёт отправки) / `sent` (отправлено) |
| `worked_by`* | varchar(255) | Никнейм оператора из `feedbacks.username` |
| `admin_rating` | int | Оценка ответа на отзыв от 1 до 10 |

---

## ❓ Таблица `questions` (Вопросы)

Здесь хранятся вопросы покупателей о товарах.

### Поля от WB

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | varchar(50) | Уникальный ID вопроса на стороне маркетплейса |
| `text` | mediumtext | Текст вопроса покупателя |
| `createdDate`* | datetime | Дата написания вопроса |
| `productName`* | varchar(255) | Название товара |
| `nmId`* | int | Артикул товара |
| `brandName`* | varchar(25) | Название бренда |

> ⚠️ **Внимание:** В методе questions нет возможности получить категорию товара

### Наши внутренние поля

| Поле | Тип | Описание |
|------|-----|----------|
| `in_processing` | tinyint(1) | Ожидает ли ответ отправки в API |
| `enrollDate`* | timestamp | Когда вопрос пришёл в наш API |
| `marketplace`* | enum('wb_zeon', 'wb_yaraton', 'wb_offele', 'wb_robophone) | Название площадки |
| `was_sent` | tinyint(1) | Ответ/отклонение отправлены |
| `send_at` | datetime | Дата отправки в API |
| `was_edit` | tinyint(1) | Ответ был отредактирован после отправки |
| `send_at_after_edited` | datetime | Дата отправки отредактированного ответа |
| `was_reject` | tinyint(1) | Вопрос отклонён (не появится на площадке) |

---

## 🗨️ Таблица `ask_responses` (Ответы на вопросы)

Ответы операторов на вопросы покупателей.

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | int | AUTO_INCREMENT, первичный ключ |
| `feedback_id`* | FK → `questions.id` | Связь с вопросом (foreign key) |
| `response_text`* | mediumtext | Текст ответа оператора |
| `created_at`* | datetime | Дата создания ответа |
| `sent_at` | datetime | Дата отправки в API |
| `status`* | enum('pending', 'sent', 'not_found_wb') | `pending` / `sent` |
| `worked_by`* | varchar(255) | Никнейм оператора из `feedbacks.username` |
| `admin_rating` | int | Оценка ответа на отзыв от 1 до 10 |

---

## 🔑 Ключевые моменты

- **Foreign Keys:** `review_responses.feedback_id` → `feedbacks.id`, `ask_responses.feedback_id` → `questions.id`
- **Статусы:** `pending` = в очереди на отправку, `sent` = успешно отправлено в API
- **Редактирование:** Поля `was_edit` и `send_at_after_edited` отслеживают правки после первой отправки
- **Жалобы:** Функционал отключится с 8 декабря

---