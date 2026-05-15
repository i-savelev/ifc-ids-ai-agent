# IFC Agent Reference

Краткая локальная справка для AI-агента по IFC и IDS в этом репозитории.

## Назначение

Этот документ не заменяет официальный IFC standard. Он нужен, чтобы агент быстро ориентировался в типовых вопросах проекта:

- что такое IFC в контексте IDS;
- как интерпретировать IFC entity, predefined type, properties, materials и relations;
- где искать более точные локальные первоисточники;
- какие ограничения и оговорки учитывать при проверке IDS against IFC.

## 1. Что такое IFC

IFC, Industry Foundation Classes, это открытая объектная схема для обмена BIM-данными. В контексте этого репозитория IFC рассматривается прежде всего как:

- набор schema versions, например `IFC2X3`, `IFC4`, `IFC4X3_ADD2`;
- набор entity classes, например `IfcWall`, `IfcDoor`, `IfcWindow`, `IfcProject`;
- система typed attributes, relations, property sets, quantity sets, materials и classifications;
- модель, по которой IDS-инструмент определяет применимость требований и проверяет их выполнение.

Важно: IDS не описывает всю BIM-модель, а задает проверяемые требования к данным, уже представленным в IFC.

Базовый локальный источник:
- [ids_Docs/UserManual/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/README.md)

## 2. IFC в логике IDS

IDS specification обычно состоит из двух частей:

- applicability: к каким IFC-объектам применяется правило;
- requirements: что у этих объектов должно, может или не должно быть.

Почти все проверки сводятся к следующему:

1. Найти IFC-объекты, подпадающие под applicability.
2. Для каждого такого объекта проверить requirements.
3. Интерпретировать результат с учетом cardinality: `Required`, `Optional`, `Prohibited`.

Ключевой смысл cardinality:

- `Required`: требование должно выполняться.
- `Optional`: отсутствие допускается, но если объект/значение есть, оно должно соответствовать правилу.
- `Prohibited`: наличие запрещено.

Основные локальные источники:
- [ids_Docs/UserManual/specifications.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/specifications.md)
- [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md)

## 3. IFC schema versions

В проекте явно встречаются:

- `IFC2X3`
- `IFC4`
- `IFC4X3_ADD2`

Это важно, потому что:

- состав entity classes меняется между версиями;
- состав predefined types меняется между версиями;
- property sets и quantity sets могут различаться;
- некоторые mapping rules отличаются, особенно для `IFC2X3`.

Если пользователь не указал версию schema, агент не должен молча переносить правила между версиями IFC.

Локальные источники:
- [ids_Docs/UserManual/entity-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/entity-facet.md)
- [ids_Docs/ImplementersDocumentation/ifc2x3-occurrence-type-mapping-table.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/ifc2x3-occurrence-type-mapping-table.md)

## 4. IFC entity и predefined type

Каждый объект IFC имеет entity class. Примеры:

- `IfcWall`
- `IfcDoor`
- `IfcWindow`
- `IfcProject`
- `IfcWindowType`

Для IDS entity facet важны два поля:

- `Name`: IFC class, в IDS обычно в `UPPERCASE`, например `IFCWALL`;
- `PredefinedType`: дополнительная типизация, например `SKYLIGHT`, `SHEAR`, `PARTITIONING`.

Практические правила:

- Entity name должен совпадать точно.
- Predefined type тоже должен совпадать точно.
- Predefined type может задаваться не только на occurrence, но и на type object.
- Если объект связан с type через `IfcRelDefinesByType`, checker может определять predefined type через type object.
- Значение `USERDEFINED` требует отдельной интерпретации через дополнительные поля вроде `ElementType` или аналогичных schema-specific механизмов.

Локальный источник:
- [ids_Docs/UserManual/entity-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/entity-facet.md)

## 5. Attribute vs Property vs Quantity

Агент должен строго различать три уровня данных:

- Attribute: встроенный атрибут самой IFC entity.
- Property: значение в property set.
- Quantity: расчетная величина в quantity set.

Примеры:

- `Name`, `Description`, `ObjectType`, `Tag` часто являются attributes.
- `FireRating` в `Pset_WallCommon` это property.
- `NetVolume` в `Qto_SlabBaseQuantities` это quantity.

Важно:

- В IDS properties и quantities проверяются через property facet.
- Не следует путать встроенный attribute `Name` с property `Name` в property set.
- Если пользователь просит проверить системное поле IFC, сначала нужно понять: это attribute или property.

Локальные источники:
- [ids_Docs/UserManual/attribute-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/attribute-facet.md)
- [ids_Docs/UserManual/property-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/property-facet.md)

## 6. Property sets и quantity sets

Свойства в IFC организованы в наборы:

- `Pset_*` для standardized property sets;
- `Qto_*` для quantity sets.

Типичные примеры:

- `Pset_WallCommon.FireRating`
- `Pset_WallCommon.ThermalTransmittance`
- `Qto_WallBaseQuantities.Length`

Практические правила:

- Для standard sets следует предпочитать standard names из IFC documentation.
- Пользовательские property sets допустимы, но не должны использовать reserved prefixes `Pset_` и `Qto_`.
- Если в IDS указан `value`, должен быть указан и `dataType`.
- Не все property types поддерживаются IDS. Single values, bounded values, lists, tables и enumerations поддерживаются; complex/reference values не поддерживаются.

Локальный источник:
- [ids_Docs/UserManual/property-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/property-facet.md)

## 7. Материалы в IFC

Материалы в IFC могут быть заданы не только как один прямой material object. Для IDS checker material facet должен учитывать как минимум:

- единичный material;
- layered materials;
- profiled materials;
- constituent materials.

Материалы обычно связываются через `IfcRelAssociatesMaterial`, но итоговая интерпретация может включать непрямые связи через type object и material sets.

Практические правила:

- Если в IDS material facet пустой, это означает наличие любого материала.
- Если указан value, он может совпасть либо с `IfcMaterial.Name`, либо с category.
- Для category IFC рекомендует значения вроде `concrete`, `steel`, `aluminium`, `block`, `brick`, `stone`, `wood`, `glass`, `gypsum`, `plastic`, `earth`.

Локальный источник:
- [ids_Docs/UserManual/material-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/material-facet.md)

## 8. Classification

Classification в IFC и IDS это не то же самое, что entity class.

- Entity class: встроенный IFC class, например `IfcBeam`.
- Classification: внешняя система классификации, например Uniclass, ETIM, CCI.

Если пользователь хочет проверить код классификации, агент должен предлагать classification facet, а не entity facet и не property facet, если речь действительно о внешней классификационной системе.

Локальный источник:
- [ids_Docs/UserManual/classification-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/classification-facet.md)

## 9. Part-of и relationship traversal

Для part-of в IDS поддерживается рекурсивная навигация по отношениям:

- `IFCRELAGGREGATES`
- `IFCRELASSIGNSTOGROUP`
- `IFCRELCONTAINEDINSPATIALSTRUCTURE`
- `IFCRELNESTS`
- `IFCRELVOIDSELEMENT`
- `IFCRELFILLSELEMENT`

Это значит, что фразы вида:

- "объект находится в пространстве"
- "элемент входит в систему"
- "окно вложено в стену"

нужно интерпретировать через relationship semantics, а не через свойства.

Локальный источник:
- [ids_Docs/UserManual/partof-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/partof-facet.md)

## 10. Числа, типы данных и точность

При проверке чисел IDS использует tolerance, а не только точное текстовое сравнение.

Ключевое правило из implementers guide:

- float value эквивалентен числу `x`, если находится в диапазоне `x * (1 - 1e-6) - 1e-6` до `x * (1 + 1e-6) + 1e-6`, границы exclusive.

Практические следствия:

- Для числовых проверок нельзя всегда использовать строковое сравнение.
- Для bounded/list/enumeration values поведение зависит от типа ограничения.
- `Total Digits` и `Fraction Digits` в IDS не поддерживаются.

Локальные источники:
- [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md)
- [ids_Docs/ImplementersDocumentation/tolerance.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/tolerance.md)

## 11. Что считать более надежным источником

При конфликте трактовок использовать приоритет:

1. Локальные test cases в `ids_Docs/ImplementersDocumentation/TestCases/`
2. Implementers documentation
3. User manual
4. Общие знания агента

Причина: test cases отражают ожидаемое поведение checker implementation точнее, чем общие объяснения.

## 12. Типовые правила ответа агента

Когда агент отвечает по проекту, он должен:

- сначала уточнить schema version IFC, если она влияет на ответ;
- отдельно назвать entity, predefined type, property set, property name и relation, если они участвуют в ответе;
- не подменять attribute property-свойством и наоборот;
- не утверждать поддержку complex/reference properties в IDS;
- помнить, что `Optional` в IDS это не "игнорировать", а "если присутствует, должно соответствовать";
- при сомнении ссылаться на конкретный локальный файл из `ids_Docs/`.

## 13. Быстрый маршрут по локальной документации

- Стартовая точка: [ids_Docs/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/README.md)
- Общее введение в IDS: [ids_Docs/UserManual/README.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/README.md)
- Сущности IFC: [ids_Docs/UserManual/entity-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/entity-facet.md)
- Атрибуты: [ids_Docs/UserManual/attribute-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/attribute-facet.md)
- Свойства и quantity: [ids_Docs/UserManual/property-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/property-facet.md)
- Материалы: [ids_Docs/UserManual/material-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/material-facet.md)
- Классификации: [ids_Docs/UserManual/classification-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/classification-facet.md)
- Part-of relations: [ids_Docs/UserManual/partof-facet.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/UserManual/partof-facet.md)
- Implementer semantics: [ids_Docs/ImplementersDocumentation/developer-guide.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/developer-guide.md)
- IFC2X3 special mapping: [ids_Docs/ImplementersDocumentation/ifc2x3-occurrence-type-mapping-table.md](/Users/ilya/Documents/GitHub/ifc-ids-ai-agent/ids_Docs/ImplementersDocumentation/ifc2x3-occurrence-type-mapping-table.md)

## 14. Чего в этом документе нет

Этот файл намеренно не содержит:

- полного перечня всех IFC entities;
- полного списка predefined types;
- полного каталога property sets;
- полного изложения EXPRESS schema.

Для этого агент должен переходить к исходной документации в `ids_Docs/` и, при необходимости, к официальной документации buildingSMART.
