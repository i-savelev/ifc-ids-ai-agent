# Анализ IFC через IfcOpenShell

## Что использовать

Для анализа модели основной набор такой:

- `ifcopenshell.open(...)` — открыть IFC;
- `model.by_type(...)` — выбрать экземпляры по IFC class;
- `entity.get_info()` — получить атрибуты сущности;
- `ifcopenshell.util.element.get_psets(...)` — получить property sets и quantities;
- `ifcopenshell.util.element.get_type(...)` — получить связанный type object;
- `ifcopenshell.util.selector` — фильтрация и адресация данных коротким query syntax;
- `ifcopenshell.schema_by_name(...)` — анализ схемы IFC без загрузки файла.

По официальной документации:

- базовый модуль `ifcopenshell` предназначен для чтения и записи IFC;
- `ifcopenshell.util` предназначен для извлечения данных из IFC relationship graph;
- `schema_by_name()` позволяет запрашивать саму IFC schema, а не только экземпляры модели.

## 1. Открыть файл и получить объекты

```python
import ifcopenshell

model = ifcopenshell.open("model.ifc")
print(model.schema_identifier)

walls = model.by_type("IfcWall")
doors = model.by_type("IfcDoor")

print("walls:", len(walls))
print("doors:", len(doors))
```

Практика:

- всегда сначала фиксируй `model.schema_identifier`;
- не переносить правила между `IFC2X3`, `IFC4` и `IFC4X3` без проверки;
- `by_type("IfcElement")` удобно для общего прохода по физическим элементам.

## 2. Читать entity attributes

```python
wall = walls[0]

print(wall.is_a())
print(wall.GlobalId)
print(wall.Name)
print(wall.PredefinedType)
print(wall.get_info())
```

Важно различать:

- `Name`, `Description`, `ObjectType`, `Tag` — это обычно attributes;
- `Pset_*.*` — это properties;
- `Qto_*.*` — это quantities.

Это совпадает с локальными правилами репозитория: не путать attribute с property.

## 3. Читать property sets и quantities

```python
from ifcopenshell.util.element import get_psets

wall = walls[0]
psets = get_psets(wall)
print(psets)

common = psets.get("Pset_WallCommon", {})
print(common.get("FireRating"))
```

Полезные параметры:

```python
get_psets(wall, psets_only=True)
get_psets(wall, qtos_only=True)
get_psets(wall, should_inherit=True)
```

`should_inherit=True` особенно важен, когда свойства приходят через type object.

## 4. Получить тип элемента

```python
from ifcopenshell.util.element import get_type

wall_type = get_type(walls[0])
if wall_type:
    print(wall_type.is_a(), wall_type.Name)
```

Это полезно, когда:

- occurrence наследует свойства от type;
- predefined type хранится на type object;
- нужно объяснить, почему IDS-check проходит или не проходит.

## 5. Фильтровать через selector syntax

```python
import ifcopenshell.util.selector

concrete_walls = ifcopenshell.util.selector.filter_elements(
    model,
    "IfcWall, material=concrete"
)

value = ifcopenshell.util.selector.get_element_value(
    walls[0],
    "Pset_WallCommon.FireRating"
)
print(value)
```

Selector особенно удобен для:

- быстрых выборок по class, material, storey, type;
- извлечения значений без ручного обхода relationship graph;
- подготовки выгрузок и правил фильтрации.

## 6. Анализ schema, а не файла

```python
import ifcopenshell

ifc4 = ifcopenshell.schema_by_name("IFC4")
wall_decl = ifc4.declaration_by_name("IfcWall")

print(wall_decl.name())
for declaration in list(ifc4.declarations())[:5]:
    print(declaration.name())
```

Это нужно, когда надо ответить на вопросы вида:

- существует ли IFC class в данной schema version;
- какие есть declarations;
- можно ли опираться на конкретный класс или тип в `IFC2X3` или `IFC4`.

Если вопрос касается допустимости конкретного attribute/property/relationship для IFC-объекта, schema query лучше считать надежнее догадки.

## 7. Минимальный чек-лист для анализа

1. Определи `schema_identifier`.
2. Найди целевые объекты через `by_type(...)` или selector.
3. Отдельно проверь attributes.
4. Отдельно проверь psets/qtos.
5. При необходимости проверь type inheritance.
6. Если спорно, проверь IFC schema через `schema_by_name(...)`.

## Официальные ссылки

- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/index.html`
- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/util/index.html`
- `https://docs.ifcopenshell.org/ifcopenshell-python/schema_querying.html`
- `https://docs.ifcopenshell.org/ifcopenshell-python/selector_syntax.html`
