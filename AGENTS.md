# AGENTS

Этот файл задает правила работы AI-агента в репозитории `ifc-ids-ai-agent`.

## Основной контекст проекта

- Репозиторий сейчас состоит в основном из локальной документации `ids_Docs/`.
- `ids_Docs/` является главным локальным источником знаний по IDS и его интерпретации поверх IFC.
- `ifcopenshell_Docs/` является локальным источником знаний по практическому использованию `ifcopenshell` и `ifctester` в рамках этого репозитория.
- Для задач, связанных с IFC, агент должен опираться не на общие воспоминания о стандарте, а сначала на локальные документы этого репозитория.

## Порядок работы агента

1. Перед ответами по IFC и IDS сначала читать [docs/ifc_agent_reference.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/docs/ifc_agent_reference.md).
2. Если нужен первоисточник по IDS, затем обращаться к `ids_Docs/UserManual/*.md`.
3. Если вопрос касается реализации проверки, edge cases или трактовки значений, затем обращаться к `ids_Docs/ImplementersDocumentation/*.md` и `ids_Docs/ImplementersDocumentation/TestCases/`.
4. Если вопрос касается Python API, анализа, редактирования IFC, создания IDS или проверки IFC по IDS через экосистему IfcOpenShell, затем обращаться к `ifcopenshell_Docs/*.md`.
5. Если локальной информации недостаточно, явно отмечать, что вывод является предположением или требует проверки по официальной документации buildingSMART или IfcOpenShell.

## Приоритет локальных источников

- [docs/ifc_agent_reference.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/docs/ifc_agent_reference.md) — короткая operational-шпаргалка для агента.
- [ids_Docs/UserManual/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/README.md) — вводная по IDS.
- [ids_Docs/UserManual/entity-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/entity-facet.md) — IFC-классы и predefined type.
- [ids_Docs/UserManual/property-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/property-facet.md) — свойства и quantity.
- [ids_Docs/UserManual/material-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/material-facet.md) — материалы.
- [ids_Docs/UserManual/partof-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/partof-facet.md) — отношения part-of.
- [ids_Docs/UserManual/classification-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/classification-facet.md) — классификации.
- [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md) — правила для разработчика и checking semantics.
- [ids_Docs/ImplementersDocumentation/tolerance.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/tolerance.md) — числовая точность.
- [ids_Docs/ImplementersDocumentation/ifc2x3-occurrence-type-mapping-table.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/ifc2x3-occurrence-type-mapping-table.md) — особенности IFC2X3.
- [ifcopenshell_Docs/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/README.md) — обзор локальной документации по `ifcopenshell` и `ifctester`.
- [ifcopenshell_Docs/analysis.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/analysis.md) — анализ IFC через `ifcopenshell`.
- [ifcopenshell_Docs/editing_ifc.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/editing_ifc.md) — создание и редактирование IFC через `ifcopenshell.api`.
- [ifcopenshell_Docs/ids.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ids.md) — обзор IDS и `IfcTester` в экосистеме IfcOpenShell.
- [ifcopenshell_Docs/ifctester_ids_api.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ifctester_ids_api.md) — детальная выжимка по `ifctester 0.8.5` из установленной библиотеки.

## Практические правила

- Не утверждать, что некое поле, свойство или relationship допустимы для объекта IFC, пока это не подтверждено локальной документацией или официальной схемой.
- Не утверждать, что некий метод, параметр API или сценарий работы `ifcopenshell` / `ifctester` поддерживается библиотекой, пока это не подтверждено локальной документацией `ifcopenshell_Docs/` или установленной библиотекой в `.venv`.
- Всегда различать:
  - IFC entity/class
  - predefined type
  - property set / quantity set
  - attribute
  - classification
  - material
  - relationship / containment / aggregation
- При объяснении различий между IFC и IDS подчеркивать, что IDS не заменяет IFC-схему, а задает требования и правила проверки к IFC-модели.
- При объяснении различий между семантикой IDS и API IfcOpenShell разделять:
  - правила стандарта IFC / IDS
  - поведение конкретной библиотеки `ifcopenshell` / `ifctester`
- При сомнениях по поведению IDS checker считать тест-кейсы в `ids_Docs/ImplementersDocumentation/TestCases/` более надежным источником, чем общие формулировки.

## Источники истины

- `README.md` — единая точка входа по проекту, архитектуре, использованию и правилам разработки.
- `TODO.md` — канонический журнал задач и текущего состояния работы.
- `AGENTS.md` — набор правил для ИИ-агента

Не создавай новые файлы вроде `ARCHITECTURE.md`, `STATE.md`, `PROGRESS.md`, `NOTES.md`, если пользователь явно не попросил об этом.

## Правила работы агента

- Перед изменениями изучай `README.md` и `TODO.md` и `AGENTS.md`
- Любую новую задачу или подзадачу сначала фиксируй в `TODO.md`.
- После завершения работы обновляй статус в `TODO.md`.
- Если по задаче есть важные договорённости для будущих агентов, отражай их в `TODO.md` или в этом файле.
- В `TODO.md` пиши только те задачи, которые связаны с непосредственным редактированием файлов проекта
- Перед изменениями сначала изучать существующую структуру и текущие паттерны в кодовой базе.
- Не делать лишние рефакторинги, переименования и массовые косметические правки без отдельного запроса.
- Предпочитать небольшие, локальные и понятные изменения.
- Если есть несколько путей реализации, выбирать самый простой и поддерживаемый.
- Если нужно принять архитектурное решение с заметными последствиями, сначала коротко описать варианты и риски.
- Не додумывать отдельный функционал, команды или сценарии сверх прямого запроса пользователя. Делать только то, что пользователь явно попросил, и сначала согласовывать любые расширения объёма.
- для устновки библиотек использовать виртуальную среду и `uv`
- подробно лошшировть код.

## Ожидания по изменениям

- Сохраняй функциональный стиль кода.
- Не меняй уже существующий код без янвго запроса.
- Если нужно внести изменения всуществующий код, уточни необходимость этого действия


## Ведение TODO

`TODO.md` используется как рабочий лог.

Рекомендуемые статусы:
- `todo`
- `in_progress`
- `done`
- `blocked`

## Стиль кода
- Писать код понятно и явно, без лишней магии.
- Предпочитать короткие функции и модули с одной понятной ответственностью.
- Не вводить абстракции заранее, если они не решают реальную текущую задачу.
- Соблюдать существующий стиль проекта, даже если в изоляции возможен другой вариант.

### Документирование (docstring):
- Используй многострочные docstrings в формате reStructuredText.
   - Пример оформления:

    def add(a: int, b: int) -> int:
        """Складывает два целых числа.
        :param a: Первое слагаемое
        :param b: Второе слагаемое
        :returns: Сумма a и b.
        """
        return a + b

- Примеры использования (опционально):
- Если уместно, добавляй раздел Example: в docstring.
- Не добавляй лишнего кода (например, тесты или вызовы функций), если это не запрошено.
- Пиши подробные docstrings на русском языке
- в названии функций используй префикс `_` для функций, которые не попадают в публичный api и предназначены для внутренного использовния на уровне модуля.

## Организация файлов
- Перед созданием нового файла проверять, нет ли уже подходящего места в текущей структуре.
- Не дробить код на большое количество мелких файлов без необходимости.
- Имена файлов и папок делать предсказуемыми и единообразными.
- Рядом держать связанные сущности, если это упрощает навигацию по проекту.

## Git
- Перед `git add`, `git commit` и любыми действиями по подготовке изменений проверять состав файлов, попадающих в коммит.
- При формировании коммитов делай описание кратким, без эмодзи
- в описание комита указывай основные пункты изменений на русском языке. Отделяй пункты простыми '-'
