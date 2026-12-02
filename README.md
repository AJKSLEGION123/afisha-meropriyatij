# Афиша мероприятий — HTML&CSS Урок 25–26

Учебный проект по теме **«Позиционирование элементов»** (`position: relative`, `position: absolute`, `z-index`, `position: fixed`).

## Структура репозитория
- `index.html` — страница с заголовком `id="top"`, тремя карточками мероприятий в один столбец и кнопкой `↑ Наверх` (`href="#top"`).
- `style.css` — оформление карточек, обёрток изображений (`position: relative`), меток даты (`position: absolute; top: 12px; left: 12px; z-index: 1`), перекрывающейся метки `Скоро` (`z-index: 2`) и фиксированной кнопки возврата (`position: fixed; right: 20px; bottom: 20px`).
- `images/` — постеры трёх мероприятий (`concert.png`, `exhibition.png`, `masterclass.png`).
