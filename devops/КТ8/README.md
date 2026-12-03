1. Версии браузеров и даты прогонов:
Chrome 160.0.8195.0 (2026-12-01)
Firefox 163.0a1 (2026-12-01)
Safari 257 preview (2026-12-02)

2. Таблица результатов шести проверок:

| Проверка и ссылка | Chrome | Firefox | Safari |
| :--- | :--- | :--- | :--- |
| [align-content-001.htm](https://github.com/web-platform-tests/wpt/blob/master/css/css-flexbox/align-content-001.htm) | PASS | PASS | PASS |
| [align-content-007.htm](https://github.com/web-platform-tests/wpt/blob/master/css/css-flexbox/align-content-007.htm) | PASS | PASS | FAIL |
| [align-self-016.html](https://github.com/web-platform-tests/wpt/blob/master/css/css-flexbox/align-self-016.html) | PASS | FAIL | FAIL |
| [flex-aspect-ratio-img-column-008.html](https://github.com/web-platform-tests/wpt/blob/master/css/css-flexbox/flex-aspect-ratio-img-column-008.html) | PASS | FAIL | PASS |
| [flex-item-max-width-min-content.html](https://github.com/web-platform-tests/wpt/blob/master/css/css-flexbox/flex-item-max-width-min-content.html) | PASS | FAIL | PASS |
| [gap-019.html](https://github.com/web-platform-tests/wpt/blob/master/css/css-flexbox/gap-019.html) | PASS | FAIL | FAIL |

3. Разбор расхождения:
Выбранная проверка: flex-item-max-width-min-content.html
Описание: Тест проверяет, что флекс-элемент с writing-mode: vertical-rl и max-width: min-content корректно ограничивается по ширине. Ожидается, что элемент будет иметь ширину 100px (значение min-content), несмотря на flex-basis: 200px. Эталон — сплошной зеленый квадрат 100x100.
Факт: Chrome и Safari проходят тест (PASS), отображая корректный квадрат. Firefox не проходит тест (FAIL), что указывает на расхождение в реализации вычисления min-content или применения max-width для флекс-элементов с вертикальным письмом.

4. Вывод и следующий шаг:
Результаты подтверждают высокий уровень поддержки Flexbox в Chrome и Safari, но выявляют потенциальную проблему в Firefox. Однако по таблице нельзя установить, является ли это багом в браузере или нестабильностью теста.
Предложение по повторной проверке: Запустить тест flex-item-max-width-min-content.html в Firefox 163.0a1, зафиксировать скриншот и проверить вычисленные стили через DevTools. Если результат снова FAIL — это подтвердит баг в Firefox. Если PASS — тест нестабилен, и вывод о баге в браузере будет неверным.
