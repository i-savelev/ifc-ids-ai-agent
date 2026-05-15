# IDS и IfcTester

## Важное разделение

- `ifcopenshell` работает с IFC-моделью: читать, анализировать, редактировать, сохранять.
- Для IDS в официальной документации экосистемы IfcOpenShell используется `ifctester`.

Если нужен именно практический API-конспект по локально установленной библиотеке, смотри [ifctester_ids_api.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ifctester_ids_api.md). Этот файл собран по коду из `.venv`, а не по общему обзору.

По официальной документации `IfcTester`:

- умеет читать и создавать IDS;
- валидирует IFC против IDS;
- формирует отчеты в нескольких форматах;
- может работать как CLI, web app и Python library.

## Состояние текущего окружения

В текущем `.venv`:

- `ifcopenshell` установлен;
- `ifctester` установлен;
- локально подтверждена версия `ifctester 0.8.5`.

## Как это соотносится с локальными правилами репозитория

Для семантики IDS здесь приоритет у локальных документов:

- [docs/ifc_agent_reference.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/docs/ifc_agent_reference.md)
- [ids_Docs/UserManual/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/README.md)
- [ids_Docs/UserManual/entity-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/entity-facet.md)
- [ids_Docs/UserManual/property-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/property-facet.md)
- [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md)

Практически:

- IFC schema отвечает на вопрос, какие сущности и структуры данных допустимы;
- IDS отвечает на вопрос, какие требования должны выполняться в конкретной IFC-модели;
- `IfcTester` является инструментом проверки этих требований.

## Минимальный пример по официальной документации

```python
import ifcopenshell
from ifctester import ids, reporter

specs = ids.Ids(title="My IDS")

spec = ids.Specification(name="External walls")
spec.applicability.append(ids.Entity(name="IFCWALL"))
spec.requirements.append(
    ids.Property(
        baseName="IsExternal",
        propertySet="Pset_WallCommon",
        dataType="IfcBoolean",
        value="TRUE",
        cardinality="required",
    )
)
specs.specifications.append(spec)

specs.to_xml("example.ids")

model = ifcopenshell.open("model.ifc")
specs.validate(model)

report = reporter.Json(specs)
report.report()
report.to_file("report.json")
```

Для полного списка конструкторов, facet-ов, отчетов и caveat-ов смотри [ifctester_ids_api.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ifcopenshell_Docs/ifctester_ids_api.md).

## Где IfcOpenShell особенно полезен рядом с IDS

Типичный рабочий цикл:

1. открыть IFC через `ifcopenshell`;
2. проанализировать target elements, attributes, psets, materials и relations;
3. сформулировать IDS-правило;
4. прогнать IDS через `ifctester`;
5. если нужно, исправить IFC обратно через `ifcopenshell.api`.

Это хорошо ложится на задачи:

- подготовка тест-кейсов для IDS checker;
- массовая очистка IFC перед валидацией;
- расследование, почему требование не сработало;
- генерация отладочных выборок по applicability.

## На что обращать внимание

- IDS не заменяет IFC schema.
- `Entity`, `PredefinedType`, `Property`, `Attribute`, `Material`, `Classification`, `PartOf` надо различать строго.
- Если checker behavior спорный, надежнее опираться на локальные test cases в `ids_Docs/ImplementersDocumentation/TestCases/`.
- Для schema-specific вопросов `IFC2X3` и `IFC4` проверка версии обязательна.

## Официальные ссылки

- `https://docs.ifcopenshell.org/ifctester.html`
- `https://docs.ifcopenshell.org/autoapi/ifctester/ids/index.html`
- `https://github.com/IfcOpenShell/IfcOpenShell`
