# ifc-ids-ai-agent

Репозиторий с локальными материалами для AI-агента по IFC, IDS и IfcOpenShell.

Основное назначение репозитория:

- хранить локальные документы по IFC и IDS;
- задавать приоритеты источников для ответов и анализа;
- фиксировать рабочие правила агента;
- поддерживать контекст для задач, связанных с проверкой, интерпретацией и редактированием IFC-моделей.

## Содержимое

- `docs/ifc_agent_reference.md` - краткая операционная шпаргалка по IFC и IDS.
- `ids_Docs/` - основной локальный корпус знаний по IDS.
- `ifcopenshell_Docs/` - локальная документация по `ifcopenshell` и `ifctester`.
- `ifc_Docs/` - каталог внешних IFC-источников и заготовка под RAG/индексацию.
- `AGENTS.md` - правила работы AI-агента в этом репозитории.
- `TODO.md` - рабочий журнал задач, связанных с редактированием файлов репозитория.

## Порядок работы

При вопросах по IFC и IDS сначала используются локальные источники в следующем порядке:

1. [docs/ifc_agent_reference.md](docs/ifc_agent_reference.md)
2. [ids_Docs/UserManual/README.md](ids_Docs/UserManual/README.md)
3. [ids_Docs/ImplementersDocumentation/developer-guide.md](ids_Docs/ImplementersDocumentation/developer-guide.md)
4. [ifcopenshell_Docs/README.md](ifcopenshell_Docs/README.md)

Для практических вопросов по `ifcopenshell` и `ifctester` используются:

- [ifcopenshell_Docs/analysis.md](ifcopenshell_Docs/analysis.md)
- [ifcopenshell_Docs/editing_ifc.md](ifcopenshell_Docs/editing_ifc.md)
- [ifcopenshell_Docs/ids.md](ifcopenshell_Docs/ids.md)
- [ifcopenshell_Docs/ifctester_ids_api.md](ifcopenshell_Docs/ifctester_ids_api.md)

## Правила интерпретации

- Правила не переносятся между версиями IFC без проверки версии схемы.
- Если локальные источники и поведение checker расходятся, приоритет у локальных test cases и документации реализации.
- Для вопросов по API библиотек приоритет у `ifcopenshell_Docs/` и установленной версии пакетов в `.venv`.

## Структура

```text
.
├── AGENTS.md
├── README.md
├── TODO.md
├── docs/
├── ids_Docs/
├── ifc_Docs/
└── ifcopenshell_Docs/
```

## Использование

Этот репозиторий используется как локальная база знаний и набор правил для AI-агента. Он не предназначен для запуска как приложение или библиотека.
