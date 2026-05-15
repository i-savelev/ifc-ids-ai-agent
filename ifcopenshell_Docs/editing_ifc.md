# Создание и редактирование IFC через IfcOpenShell

## Базовый принцип

Для редактирования лучше опираться на `ifcopenshell.api`, а не на ручное создание каждой relationship-сущности через низкоуровневые вызовы. По официальной документации `ifcopenshell.api` скрывает часть сложности IFC schema:

- различия между версиями IFC;
- служебные relationship-объекты;
- cleanup после редактирования;
- часть authoring semantics.

## 1. Создать пустую модель

```python
import ifcopenshell.api.project

model = ifcopenshell.api.project.create_file(version="IFC4")
print(model.schema_identifier)
```

Поддерживаемые значения в установленной версии:

- `IFC2X3`
- `IFC4`
- `IFC4X3`

## 2. Создать сущности

```python
import ifcopenshell.api.root

project = ifcopenshell.api.root.create_entity(
    model, ifc_class="IfcProject", name="Demo Project"
)
site = ifcopenshell.api.root.create_entity(
    model, ifc_class="IfcSite", name="Site"
)
building = ifcopenshell.api.root.create_entity(
    model, ifc_class="IfcBuilding", name="Building"
)
storey = ifcopenshell.api.root.create_entity(
    model, ifc_class="IfcBuildingStorey", name="Level 1"
)
wall = ifcopenshell.api.root.create_entity(
    model, ifc_class="IfcWall", name="Wall A"
)
```

Если нужен type object:

```python
wall_type = ifcopenshell.api.root.create_entity(
    model, ifc_class="IfcWallType", name="Wall Type A"
)
```

## 3. Собрать spatial hierarchy

```python
import ifcopenshell.api.aggregate
import ifcopenshell.api.spatial

ifcopenshell.api.aggregate.assign_object(model, products=[site], relating_object=project)
ifcopenshell.api.aggregate.assign_object(model, products=[building], relating_object=site)
ifcopenshell.api.aggregate.assign_object(model, products=[storey], relating_object=building)

ifcopenshell.api.spatial.assign_container(
    model, products=[wall], relating_structure=storey
)
```

Практический смысл:

- `aggregate.assign_object(...)` собирает дерево `project -> site -> building -> storey`;
- `spatial.assign_container(...)` помещает физический элемент в spatial structure.

## 4. Редактировать attributes

```python
import ifcopenshell.api.attribute

ifcopenshell.api.attribute.edit_attributes(
    model,
    product=wall,
    attributes={
        "Name": "Wall A-01",
        "Description": "Перегородка",
        "ObjectType": "Partition",
    },
)
```

Это путь для встроенных IFC attributes. Не использовать его для `Pset_*` свойств.

## 5. Добавить и изменить property set

```python
import ifcopenshell.api.pset

pset = ifcopenshell.api.pset.add_pset(
    model,
    product=wall,
    name="Pset_WallCommon",
)

ifcopenshell.api.pset.edit_pset(
    model,
    pset=pset,
    properties={
        "FireRating": "EI60",
        "IsExternal": False,
    },
)
```

Для удаления свойства:

```python
ifcopenshell.api.pset.edit_pset(
    model,
    pset=pset,
    properties={"FireRating": None},
    should_purge=True,
)
```

Замечание:

- IfcOpenShell пытается подобрать IFC datatype автоматически;
- для стандартных `Pset_*` это особенно полезно;
- если свойства нестандартные, нужно внимательнее следить за datatype и именованием.

## 6. Массовое редактирование через selector

```python
import ifcopenshell.util.selector

walls = ifcopenshell.util.selector.filter_elements(model, "IfcWall")
ifcopenshell.util.selector.set_element_value(
    model,
    walls,
    "Name",
    "Unified wall name",
)
```

Этот подход полезен для:

- быстрых массовых правок;
- нормализации значений;
- скриптов миграции и cleanup.

Но для сложных правок все равно лучше явно понимать, меняется attribute, property, material или relationship.

## 7. Сохранить файл

```python
model.write("out.ifc")
```

Перед сохранением имеет смысл проверить:

1. правильную schema version;
2. корректность spatial hierarchy;
3. не перепутаны ли attributes и properties;
4. действительно ли изменены occurrence или type object.

## Что не делать

- не редактировать IFC вслепую без проверки `schema_identifier`;
- не путать `PredefinedType` с property;
- не хранить свойства в attributes, если это должен быть `Pset_*`;
- не считать, что любая строка или relationship допустимы для любого IFC class без проверки schema.

## Официальные ссылки

- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/api/index.html`
- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/api/project/create_file/index.html`
- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/api/root/create_entity/index.html`
- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/api/pset/edit_pset/index.html`
- `https://docs.ifcopenshell.org/autoapi/ifcopenshell/util/selector/index.html`
