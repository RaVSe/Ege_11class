# Информатика — 11 класс

Учебные материалы для занятий и подготовки к ЕГЭ по информатике: условия задач, разобранные примеры и задания для совместного решения на Python.

## Материалы

- [Python с нуля для ЕГЭ (уровень 60+)](ege_python_60plus.ipynb) — единый учебный блокнот с теорией и практикой.

### Практикумы ЕГЭ 2027 по номерам (формат OpenFIPI, 3 уровня сложности, скрытые решения)

В каждом `practice.ipynb` собрано по **9 актуальных задач** из открытого банка [OpenFIPI](https://openfipi.devinf.ru/tasks_ege/) (3 базовых → 3 средних → 3 сложных). Под каждой задачей оставлена ячейка `# Ваше решение`, а ответ и эталонный код на Python скрыты в отдельных сворачиваемых блоках.

| Раздел | Тема | Практикум ЕГЭ 2027 | Доп. материалы | Кому из группы (знают базу) |
| --- | --- | --- | --- | --- |
| [ЕГЭ, задание № 2](01-ege/task-02/README.md) | Логические выражения и таблицы истинности | [practice.ipynb](01-ege/task-02/practice.ipynb) | [solutions.ipynb](01-ege/task-02/solutions.ipynb) | Уч. 1, Уч. 2, Уч. 3 |
| [ЕГЭ, задание № 5](01-ege/task-05/README.md) | Анализ алгоритмов (системы счисления, строки) | [practice.ipynb](01-ege/task-05/practice.ipynb) | — | Уч. 2 |
| [ЕГЭ, задание № 6](01-ege/task-06/README.md) | Исполнитель Черепаха | [practice.ipynb](01-ege/task-06/practice.ipynb) | — | Уч. 2 |
| [ЕГЭ, задание № 7](01-ege/task-07/README.md) | Кодирование графики, звука и передача данных | [practice.ipynb](01-ege/task-07/practice.ipynb) | — | Уч. 1, Уч. 2, Уч. 3, Уч. 4 |
| [ЕГЭ, задание № 8](01-ege/task-08/README.md) | Комбинаторика (слова и числа, `itertools`) | [practice.ipynb](01-ege/task-08/practice.ipynb) | — | Уч. 2 |
| [ЕГЭ, задание № 11](01-ege/task-11/README.md) | Вычисление количества информации | [practice.ipynb](01-ege/task-11/practice.ipynb) | — | Уч. 1, Уч. 4 |
| [ЕГЭ, задание № 13](01-ege/task-13/README.md) | IP-адресация и маски сетей (`ipaddress`) | [practice.ipynb](01-ege/task-13/practice.ipynb) | — | Уч. 1 |
| [ЕГЭ, задание № 14](01-ege/task-14/README.md) | Позиционные системы счисления | [practice.ipynb](01-ege/task-14/practice.ipynb) | — | Уч. 1, Уч. 2 |
| [ЕГЭ, задание № 15](01-ege/task-15/README.md) | Алгебра логики (`ДЕЛ`, битовые маски, плоскость, отрезки) | [practice.ipynb](01-ege/task-15/practice.ipynb) | [solution.ipynb](01-ege/task-15/solution.ipynb) | Уч. 1, Уч. 2 |

## Структура

```text
01-ege/
├── task-02/
│   ├── README.md
│   ├── practice.ipynb       # 9 задач ЕГЭ 2027 (скрытые ответы и решения)
│   ├── solutions.ipynb      # Разобранные примеры и классная работа
│   └── assets/              # Иллюстрации к заданиям
├── task-05/                 # README.md + practice.ipynb
├── task-06/                 # README.md + practice.ipynb
├── task-07/                 # README.md + practice.ipynb
├── task-08/                 # README.md + practice.ipynb
├── task-11/                 # README.md + practice.ipynb
├── task-13/                 # README.md + practice.ipynb
├── task-14/                 # README.md + practice.ipynb
├── task-15/                 # README.md + practice.ipynb + solution.ipynb
└── task-19-21/              # Резерв под теорию игр
ege_python_60plus.ipynb      # Общий курс Python с нуля (60+)
requirements.txt             # Зависимости для запуска ноутбуков
```

## Работа в VS Code на Windows

Нужны установленный Python 3.10 или новее, VS Code и расширения Python и Jupyter от Microsoft.

1. Откройте корневую папку проекта в VS Code.
2. В терминале PowerShell создайте окружение, если папки `venv` ещё нет:

   ```powershell
   py -3 -m venv venv
   ```

3. Установите зависимости из корня проекта:

   ```powershell
   .\venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

4. Откройте `01-ege/task-02/solutions.ipynb`. В меню выбора ядра (**Select Kernel**) выберите Python из `venv` этого проекта.
5. Выполняйте ячейки сверху вниз. Код для новых задач пишите вместо комментария `# Ваше решение`.

Активация окружения в PowerShell не требуется: команды выше обращаются к его Python напрямую. Папка `venv` создаётся на каждом компьютере и исключена из Git через `.gitignore`.

Если проект перенесён с другого компьютера или Python был удалён, старое окружение может перестать запускаться. В таком случае установите Python, переименуйте старую папку `venv` в `venv.backup` и повторите шаги создания окружения и установки зависимостей. Удалять резервную копию следует после проверки запуска ноутбука.

Для просмотра материалов запускать Python не нужно — откройте ноутбук на GitHub. Для работы локально сохраняйте структуру папок, чтобы ссылки на изображения оставались рабочими.

## Источники заданий

Ссылки на страницы задач приведены в ноутбуке рядом с условиями. Исходное фото и поясняющая схема находятся в `01-ege/task-02/assets/`.
