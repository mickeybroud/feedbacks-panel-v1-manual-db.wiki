# Инструкция по структуре БД для работы с отзывами и вопросами

Гайд по таблицам, которые хранят инфу об отзывах и вопросах с маркетплейсов.

---

## 📋 Таблица `feedbacks` (Отзывы)

Здесь живут все отзывы с маркетплейса.

### Поля от WB (приходят извне)

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | string/int | Уникальный ID отзыва на стороне маркетплейса |
| `text` | string | Комментарий пользователя |
| `pros` | string | Плюсы товара |
| `cons` | string | Минусы товара |
| `productValuation`* | int | Оценка товара (1-5) |
| `createdDate`* | datetime | Дата написания отзыва |
| `productName`* | string | Название товара |
| `nmId`* | string/int | Артикул товара |
| `username` | string | Имя клиента |
| `brandName`* | string | Название бренда |
| `lastOrderCreatedAt` | datetime | Дата покупки |
| `subjectName` | string | Категория товара (пока не заполняется, можно включить) |

> **Обозначение:** `*` = обязательное поле, всегда приходит и не может быть NULL

### Наши внутренние поля

| Поле | Тип | Описание |
|------|-----|----------|
| `in_processing` | boolean | Ожидает ли ответ отправки в API |
| `enrollDate`* | datetime | Когда отзыв пришёл в наш API |
| `marketplace`* | string | Название площадки (WB, Ozon и т.д.) |
| `was_sent` | boolean | Ответ/жалоба отправлены |
| `send_at` | datetime | Дата отправки ответа/жалобы в API |
| `was_edit` | boolean | Ответ был отредактирован после отправки |
| `send_at_after_edited` | datetime | Дата отправки отредактированного ответа |
| `was_reported` | boolean | ⚠️ **Временно не используется** (метод жалоб отключается с 8 декабря) |
| `enrollDate_after_reported` | datetime | Когда отзыв вернулся после отклонённой жалобы |
| `send_at_after_reported` | datetime | Дата отправки ответа после возврата жалобы |

---

## 💬 Таблица `review_responses` (Ответы на отзывы)

Тут хранятся все ответы операторов на отзывы.

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | int | AUTO_INCREMENT, первичный ключ |
| `feedback_id`* | FK → `feedbacks.id` | Связь с отзывом (foreign key) |
| `response_text`* | text | Текст ответа оператора |
| `created_at`* | datetime | Дата создания ответа |
| `sent_at` | datetime | Дата отправки в API |
| `status`* | enum | `pending` (ждёт отправки) / `sent` (отправлено) |
| `worked_by`* | string | Никнейм оператора из `feedbacks.username` |

---

## ❓ Таблица `questions` (Вопросы)

Здесь хранятся вопросы покупателей о товарах.

### Поля от WB

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | string/int | Уникальный ID вопроса на стороне маркетплейса |
| `text` | string | Текст вопроса покупателя |
| `createdDate`* | datetime | Дата написания вопроса |
| `productName`* | string | Название товара |
| `nmId`* | string/int | Артикул товара |
| `brandName`* | string | Название бренда |

> ⚠️ **Внимание:** В методе questions сейчас нет возможности получить категорию товара

### Наши внутренние поля

| Поле | Тип | Описание |
|------|-----|----------|
| `in_processing` | boolean | Ожидает ли ответ отправки в API |
| `enrollDate`* | datetime | Когда вопрос пришёл в наш API |
| `marketplace`* | string | Название площадки |
| `was_sent` | boolean | Ответ/отклонение отправлены |
| `send_at` | datetime | Дата отправки в API |
| `was_edit` | boolean | Ответ был отредактирован после отправки |
| `send_at_after_edited` | datetime | Дата отправки отредактированного ответа |
| `was_reject` | boolean | Вопрос отклонён (не появится на площадке) |

---

## 🗨️ Таблица `ask_responses` (Ответы на вопросы)

Ответы операторов на вопросы покупателей.

| Поле | Тип | Описание |
|------|-----|----------|
| `id`* | int | AUTO_INCREMENT, первичный ключ |
| `feedback_id`* | FK → `questions.id` | Связь с вопросом (foreign key) |
| `response_text`* | text | Текст ответа оператора |
| `created_at`* | datetime | Дата создания ответа |
| `sent_at` | datetime | Дата отправки в API |
| `status`* | enum | `pending` / `sent` |
| `worked_by`* | string | Никнейм оператора из `feedbacks.username` |

---

## 🔑 Ключевые моменты

- **Foreign Keys:** `review_responses.feedback_id` → `feedbacks.id`, `ask_responses.feedback_id` → `questions.id`
- **Статусы:** `pending` = в очереди на отправку, `sent` = успешно отправлено в API
- **Редактирование:** Поля `was_edit` и `send_at_after_edited` отслеживают правки после первой отправки
- **Жалобы:** Функционал временно отключён с 8 декабря

---

**Вопросы?** Пиши, разберёмся! 🚀