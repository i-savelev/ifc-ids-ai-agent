# IfcTester 0.8.5: создание IDS и проверка IFC

Этот файл собран прямо по локально установленной библиотеке:

- [ids.py](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/.venv/lib/python3.13/site-packages/ifctester/ids.py)
- [facet.py](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/.venv/lib/python3.13/site-packages/ifctester/facet.py)
- [reporter.py](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/.venv/lib/python3.13/site-packages/ifctester/reporter.py)
- [__main__.py](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/.venv/lib/python3.13/site-packages/ifctester/__main__.py)
- [ids.xsd](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/.venv/lib/python3.13/site-packages/ifctester/ids.xsd)

Локально подтверждено:

- `ifctester.__version__ == 0.8.5`

## Что есть в библиотеке

Основной API делится на три части:

- `ifctester.ids` — чтение, создание, сериализация и валидация IDS;
- `ifctester.facet` — facet-ы applicability/requirements и `Restriction`;
- `ifctester.reporter` — вывод результатов в `Console`, `Txt`, `Json`, `Html`, `Ods`, `OdsSummary`, `Bcf`.

## 1. Точки входа

В `ifctester.ids` есть три базовые функции:

```python
from ifctester import ids

ids.open(filepath: str, validate: bool = False) -> Ids
ids.from_string(xml: str, validate: bool = False) -> Ids
ids.get_schema()
```

Поведение:

- `open(...)` читает `.ids` с диска;
- `from_string(...)` читает XML-строку;
- `validate=True` проверяет XML против `ids.xsd`;
- при XSD-ошибке выбрасывается `IdsXmlValidationError`.

## 2. Объект `Ids`

Конструктор:

```python
ids.Ids(
    title: str | None = "Untitled",
    copyright=None,
    version=None,
    description=None,
    author=None,
    date=None,
    purpose=None,
    milestone=None,
)
```

Что хранит:

- `specifications: list[Specification]`
- `info: dict[str, Any]`
- `filepath` и `filename` заполняются при `validate(..., filepath=...)`

Практические детали из кода:

- `title` по умолчанию становится `"Untitled"`;
- `author` сохраняется только если строка содержит `@`;
- `date` сохраняется только если это валидная ISO-дата;
- `to_xml(...)` пишет XML и возвращает `get_schema().is_valid(filepath)`.

Основные методы:

```python
ids_obj.asdict() -> dict
ids_obj.parse(data) -> Ids
ids_obj.to_string()
ids_obj.to_xml(filepath="output.xml")
ids_obj.validate(ifc_file, should_filter_version=False, filepath=None) -> None
```

`validate(...)` делает следующее:

1. очищает кэши `get_pset` и `get_psets`;
2. для каждой `Specification` вызывает `reset_status()`;
3. проверяет `ifcVersion`;
4. валидирует IFC по applicability и requirements.

## 3. Объект `Specification`

Конструктор:

```python
ids.Specification(
    name="Unnamed",
    minOccurs=0,
    maxOccurs="unbounded",
    ifcVersion=["IFC2X3", "IFC4", "IFC4X3_ADD2"],
    identifier=None,
    description=None,
    instructions=None,
)
```

Основные поля:

- `applicability: list[Facet]`
- `requirements: list[Facet]`
- `minOccurs`, `maxOccurs`
- `ifcVersion`
- `identifier`, `description`, `instructions`

Внутренние поля результата после `validate(...)`:

- `applicable_entities`
- `passed_entities`
- `failed_entities`
- `status`
- `is_ifc_version`

Cardinality specification вычисляется так:

- `required` если `minOccurs != 0`
- `optional` если `minOccurs == 0` и `maxOccurs != 0`
- `prohibited` если `maxOccurs == 0`

Есть удобный метод:

```python
spec.get_usage() -> "required" | "optional" | "prohibited"
spec.set_usage("required" | "optional" | "prohibited")
```

`validate(...)` на уровне `Specification`:

1. делает broadphase filter по `applicability`;
2. повторно проверяет applicability facet-ы на каждом элементе;
3. для каждого applicable element вызывает все requirement facet-ы;
4. собирает `passed_entities`, `failed_entities` и `facet.failures`;
5. вычисляет итоговый `status`.

## 4. Доступные facet-ы

Конструкторы из `ifctester.facet`:

```python
ids.Entity(name="IFCWALL", predefinedType=None, instructions=None)
ids.Attribute(name="Name", value=None, cardinality="required", instructions=None)
ids.Classification(value=None, system=None, uri=None, cardinality="required", instructions=None)
ids.PartOf(name="IFCWALL", predefinedType=None, relation=None, cardinality="required", instructions=None)
ids.Property(propertySet="Property_Set", baseName="PropertyName", value=None, dataType=None, uri=None, cardinality="required", instructions=None)
ids.Material(value=None, uri=None, cardinality="required", instructions=None)
ids.Restriction(options=None, base="string")
```

Поддерживаемые cardinality facet-ов:

- `required`
- `optional`
- `prohibited`

## 5. Как facet-ы реально работают

### `Entity`

Используется для IFC class и `PredefinedType`.

Особенности:

- `filter(...)` стартует с `ifc_file.by_type(self.name, include_subtypes=False)`;
- если класса нет и имя не заканчивается на `TYPE`, для `IFC2X3` пытается найти `ClassType` и развернуть его в occurrences;
- `predefinedType` проверяется через `ifcopenshell.util.element.get_predefined_type(...)`;
- для `USERDEFINED` вызывается `ifcopenshell.util.element.is_userdefined_type(...)`.

### `Attribute`

Проверяет только forward attributes.

Особенности:

- inverse-атрибуты и не-forward поля не считаются валидной целью;
- `None`, пустая строка, пустой tuple и `LOGICAL UNKNOWN` трактуются как пустое значение;
- строки сравниваются case-sensitive;
- если required `value` задан строкой, библиотека пытается привести ее к типу фактического значения;
- для `float` используется tolerance-функция `is_x(...)`.

### `Classification`

Проверяет классификационные ссылки через `ifcopenshell.util.classification`.

Особенности:

- стартует с `IfcObjectDefinition`;
- смотрит как leaf references, так и inherited references;
- `value` проверяется по `Identification` или `ItemReference`;
- `system` проверяется по имени classification system.

### `PartOf`

Поддерживает relationship traversal, в том числе:

- без `relation` использует общий `get_parent(...)`;
- `IFCRELAGGREGATES`
- `IFCRELASSIGNSTOGROUP`
- `IFCRELCONTAINEDINSPATIALSTRUCTURE`
- `IFCRELNESTS`
- `IFCRELVOIDSELEMENT IFCRELFILLSELEMENT`

Особенности:

- может проверять и `name`, и `predefinedType`;
- возвращает причины `NOVALUE`, `ENTITY`, `PREDEFINEDTYPE`, `PROHIBITED`.

### `Property`

Это главный facet для properties и quantities.

Особенности фильтра:

- в `IFC2X3` стартует с `IfcObjectDefinition`;
- в более новых схемах дополнительно включает `IfcMaterialDefinition` и `IfcProfileDef`.

Что реально поддерживает `__call__(...)`:

- `IfcPropertySingleValue`
- `IfcPhysicalSimpleQuantity`
- `IfcPropertyEnumeratedValue`
- `IfcPropertyListValue`
- `IfcPropertyBoundedValue`
- `IfcPropertyTableValue`
- `IfcPreDefinedPropertySet`

Что делает при проверке:

1. находит `propertySet`;
2. находит `baseName`;
3. если задан `dataType`, сравнивает его с фактическим типом;
4. для unit-based values конвертирует значения через `ifcopenshell.util.unit`;
5. если задан `value`, сравнивает значение с учетом типа и частично с учетом списков/таблиц/enum.

Практически важный caveat:

- property-checking лезет в project units;
- на тестовой модели без `IfcProject.UnitsInContext` validation может упасть внутри `ifcopenshell.util.unit.get_property_unit(...)`.

То есть для надежной валидации property facet-ов IFC лучше иметь хотя бы:

- `IfcProject`
- assignment units

### `Material`

Берет материал через `ifcopenshell.util.element.get_material(inst, should_skip_usage=True)`.

Поддерживает:

- `IfcMaterial`
- `IfcMaterialList`
- `IfcMaterialLayerSet`
- `IfcMaterialProfileSet`
- `IfcMaterialConstituentSet`

Сравнение `value` идет по набору имен и категорий, которые библиотека собирает из material object и элементов material set.

## 6. `Restriction`

Конструктор:

```python
ids.Restriction(options=None, base="string")
```

Пример:

```python
ids.Restriction(
    options={"enumeration": ["A", "B", "C"]},
    base="string",
)
```

Поддерживаемые ограничения по коду `__eq__`:

- `enumeration`
- `pattern`
- `length`
- `maxLength`
- `minLength`
- `maxExclusive`
- `maxInclusive`
- `minExclusive`
- `minInclusive`

В `asdict()` также сериализуются:

- `totalDigits`
- `fractionDigits`

Но фактическая проверка в `__eq__` для них не реализована.

## 7. Минимальный Python workflow

### Создать IDS программно

```python
from ifctester import ids

specs = ids.Ids(
    title="Wall requirements",
    author="qa@example.com",
    purpose="Model audit",
)

spec = ids.Specification(
    name="Walls must have FireRating",
    minOccurs=1,
    ifcVersion=["IFC4"],
)

spec.applicability.append(ids.Entity(name="IFCWALL"))
spec.requirements.append(
    ids.Property(
        propertySet="Pset_WallCommon",
        baseName="FireRating",
        value="EI60",
        dataType="IfcLabel",
        cardinality="required",
    )
)

specs.specifications.append(spec)
specs.to_xml("walls.ids")
```

### Прочитать IDS обратно

```python
from ifctester import ids

specs = ids.open("walls.ids", validate=True)
```

### Валидировать IFC по IDS

```python
import ifcopenshell
from ifctester import ids

model = ifcopenshell.open("model.ifc")
specs = ids.open("walls.ids", validate=True)
specs.validate(model, filepath="model.ifc")
```

### Получить JSON-результат

```python
from ifctester import reporter

rep = reporter.Json(specs)
results = rep.report()
rep.to_file("report.json")
```

## 8. Минимальный end-to-end пример, проверенный локально

Этот сценарий был локально прогнан на `ifctester 0.8.5` и `ifcopenshell 0.8.5`.

```python
import ifcopenshell
import ifcopenshell.api.project
import ifcopenshell.api.root
import ifcopenshell.api.pset
import ifcopenshell.api.unit
from ifctester import ids, reporter

model = ifcopenshell.api.project.create_file(version="IFC4")
project = ifcopenshell.api.root.create_entity(model, ifc_class="IfcProject", name="Demo Project")
ifcopenshell.api.unit.assign_unit(model)

wall = ifcopenshell.api.root.create_entity(model, ifc_class="IfcWall", name="Wall A")
pset = ifcopenshell.api.pset.add_pset(model, product=wall, name="Pset_WallCommon")
ifcopenshell.api.pset.edit_pset(
    model,
    pset=pset,
    properties={"FireRating": "EI60", "IsExternal": False},
)
model.write("demo.ifc")

specs = ids.Ids(title="Demo IDS", author="test@example.com")
spec = ids.Specification(name="Wall properties", minOccurs=1)
spec.applicability.append(ids.Entity(name="IFCWALL"))
spec.requirements.append(
    ids.Property(
        propertySet="Pset_WallCommon",
        baseName="FireRating",
        value="EI60",
        dataType="IfcLabel",
    )
)
spec.requirements.append(
    ids.Property(
        propertySet="Pset_WallCommon",
        baseName="IsExternal",
        value="false",
        dataType="IfcBoolean",
    )
)
specs.specifications.append(spec)
specs.to_xml("demo.ids")

loaded = ids.open("demo.ids", validate=True)
loaded.validate(ifcopenshell.open("demo.ifc"), filepath="demo.ifc")

rep = reporter.Json(loaded)
results = rep.report()
print(results["status"])
rep.to_file("report.json")
```

## 9. Репортеры

Доступные классы:

```python
reporter.Console(ids_obj, use_colour=True)
reporter.Txt(ids_obj)
reporter.Json(ids_obj, hide_skipped=False)
reporter.Html(ids_obj, hide_skipped=False)
reporter.Ods(ids_obj, excel_safe=False)
reporter.OdsSummary(ids_obj, excel_safe=False)
reporter.Bcf(ids_obj, hide_skipped=False)
```

Практически:

- `Console.report()` печатает в stdout;
- `Txt` накапливает plain text;
- `Json.report()` возвращает dict-структуру результата;
- `Html.to_file(...)` пишет HTML через шаблон `templates/report.html`;
- `Ods` и `OdsSummary` пишут spreadsheet;
- `Bcf` формирует BCF.

`Json.report()` считает:

- `status`
- `total_specifications`
- `total_requirements`
- `total_checks`
- проценты pass/fail

А внутри каждой specification:

- `applicable_entities`
- `requirements`
- `cardinality`
- `is_ifc_version`
- `is_skipped`

## 10. CLI

Локальный `-h` для установленной версии:

```text
usage: __main__.py [-h] [-r REPORTER] [--no-color] [--excel-safe] [-o OUTPUT]
                   ids [ifc]
```

Поддерживаемые reporter names в `__main__.py`:

- `Console`
- `Txt`
- `Json`
- `Html`
- `Ods`
- `OdsSummary`
- `Bcf`

Примеры:

```bash
.venv/bin/python -m ifctester example.ids example.ifc
.venv/bin/python -m ifctester example.ids example.ifc -r Json -o report.json
.venv/bin/python -m ifctester example.ids example.ifc -r Html -o report.html
```

CLI-поведение из кода:

- проверяет расширение `.ids`;
- проверяет расширение `.ifc`;
- вызывает `ids.open(...)`;
- открывает IFC через `ifcopenshell.open(...)`;
- вызывает `specs.validate(...)`;
- затем выбранный reporter.

## 11. Практические caveat-ы из реального кода

- Для property-checking лучше использовать модель с `IfcProject` и units.
- `author` в `Ids(...)` silently отбрасывается, если нет `@`.
- `date` silently отбрасывается, если не ISO-формат.
- `Attribute` не предназначен для inverse-атрибутов.
- `Restriction.asdict()` умеет сериализовать больше ограничений, чем реально сравнивает `Restriction.__eq__()`.
- `Specification.ifcVersion` по умолчанию: `["IFC2X3", "IFC4", "IFC4X3_ADD2"]`.

## 12. Что использовать в этом репозитории вместе с IfcTester

Для семантики facet-ов и трактовки результатов лучше читать вместе с:

- [docs/ifc_agent_reference.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/docs/ifc_agent_reference.md)
- [ids_Docs/UserManual/specifications.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/specifications.md)
- [ids_Docs/UserManual/entity-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/entity-facet.md)
- [ids_Docs/UserManual/attribute-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/attribute-facet.md)
- [ids_Docs/UserManual/property-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/property-facet.md)
- [ids_Docs/UserManual/material-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/material-facet.md)
- [ids_Docs/UserManual/partof-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/partof-facet.md)
- [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md)
