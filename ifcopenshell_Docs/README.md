# IfcOpenShell Docs

Короткая локальная документация по `ifcopenshell` для задач:

- анализа IFC-моделей;
- редактирования IFC-моделей;
- работы с IDS через инструменты экосистемы IfcOpenShell.

## Контекст этого репозитория

- В `.venv` установлен `ifcopenshell` версии `0.8.5`.
- Пакет `ifctester` в текущем `.venv` установлен.
- Для семантики IFC и IDS в этом репозитории приоритет у локальных документов:
  - [docs/ifc_agent_reference.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/docs/ifc_agent_reference.md)
  - [ids_Docs/UserManual/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/README.md)
  - [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md)

Важно: `ifcopenshell` и `ifctester` помогают читать, редактировать и валидировать данные, но не заменяют IFC schema и не заменяют смысловые правила IDS.

## Структура

- [analysis.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/analysis.md) — чтение и анализ IFC.
- [editing_ifc.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/editing_ifc.md) — создание и редактирование IFC.
- [ids.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ids.md) — IDS и `IfcTester` в экосистеме IfcOpenShell.
- [ifctester_ids_api.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ifctester_ids_api.md) — детальная выжимка по `ifctester 0.8.5` прямо из установленной библиотеки.

## Официальные источники

- Docs: `https://docs.ifcopenshell.org/`
- Python API: `https://docs.ifcopenshell.org/autoapi/index.html`
- Repo: `https://github.com/IfcOpenShell/IfcOpenShell`

## Быстрый старт

```python
import ifcopenshell

model = ifcopenshell.open("model.ifc")
print(model.schema_identifier)

walls = model.by_type("IfcWall")
for wall in walls[:5]:
    print(wall.id(), wall.GlobalId, wall.Name)
```

Если нужно именно проверять IFC против IDS, смотри [ids.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ids.md): по официальной документации для этого используется `ifctester`.
