# IFC Sources Catalog

Подборка источников для RAG по IFC с приоритетом на официальные документы buildingSMART.

## 1. Основные официальные источники

### 1.1 IFC overview

- Source: buildingSMART Technical
- URL: `https://technical.buildingsmart.org/standards/ifc/?lang=en`
- Зачем нужен:
  - дает официальное введение в IFC;
  - фиксирует, что IFC является открытым международным стандартом;
  - полезен как верхнеуровневый обзорный документ для retrieval по общим вопросам.
- Роль в RAG: `overview`
- Приоритет: высокий

### 1.2 IFC 4.3 HTML documentation

- Source: buildingSMART official docs
- URL: `https://ifc43-docs.standards.buildingsmart.org/`
- Прямой index:
  - `https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/index.htm`
- Прямой contents:
  - `https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/toc.html`
- Зачем нужен:
  - самый полезный первоисточник для entity definitions, attributes, relationships, examples, changelogs;
  - содержит lexical pages по сущностям и enum'ам;
  - подходит как основное ядро RAG по IFC4X3.
- Роль в RAG: `primary_schema_docs`
- Приоритет: максимальный

### 1.3 IFC4 official release documentation

- Source: buildingSMART official release
- URL: `https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2_TC1/HTML/`
- Зачем нужен:
  - нужен для задач, где важно сравнение IFC4 vs IFC4X3;
  - полезен для legacy-моделей и проверки версии schema.
- Роль в RAG: `legacy_release_docs`
- Приоритет: высокий

### 1.4 IFC2x3 official release documentation

- Source: buildingSMART official release
- URL: `https://standards.buildingsmart.org/IFC/RELEASE/IFC2x3/TC1/HTML/`
- Зачем нужен:
  - нужен для очень большого числа старых IFC-моделей;
  - особенно важен для совместимости IDS/IFC checker logic.
- Роль в RAG: `legacy_release_docs`
- Приоритет: высокий

## 2. Машиночитаемые и разработческие источники

### 2.1 IFC4.3.x-development repository

- Source: official buildingSMART GitHub
- URL: `https://github.com/buildingSMART/IFC4.3.x-development`
- Зачем нужен:
  - содержит исходники спецификации;
  - содержит `content`, `docs`, `schemas`, `reference_schemas`;
  - полезен для извлечения markdown-источников и schema-артефактов для более качественного RAG.
- Роль в RAG: `source_repo`
- Приоритет: максимальный

### 2.2 IFC4.3 reference schemas

- Source: official buildingSMART GitHub
- URL: `https://github.com/buildingSMART/IFC4.3.x-development/tree/master/reference_schemas`
- Зачем нужен:
  - полезен для получения schema-level артефактов;
  - может использоваться отдельно от HTML-документации для структурного retrieval.
- Роль в RAG: `schema_artifacts`
- Приоритет: высокий

## 3. Реализационные и вспомогательные источники

### 3.1 IFC Implementation Guidance

- Source: buildingSMART Technical
- URL: `https://technical.buildingsmart.org/resources/ifcimplementationguidance/`
- Зачем нужен:
  - полезен для практических вопросов импорта/экспорта и интерпретации IFC;
  - содержит ссылки на implementation guides, agreements, header guidance, ifcXML guidance.
- Роль в RAG: `implementation_guidance`
- Приоритет: средний

### 3.2 Sample/Test Files

- Source: official buildingSMART GitHub
- URL: `https://github.com/buildingSMART/Sample-Test-Files`
- Зачем нужен:
  - полезен как корпус реальных образцов IFC-файлов;
  - подходит для retrieval по примерам и для тестирования пайплайна.
- Роль в RAG: `examples`
- Приоритет: средний

## 4. Семантическое обогащение через bSDD

### 4.1 bSDD service overview

- Source: buildingSMART
- URL: `https://www.buildingsmart.org/users/services/buildingsmart-data-dictionary/`
- Зачем нужен:
  - дает понимание, что bSDD это сервис словарей и определений, а не замена IFC specification;
  - полезен как справочник терминов, свойств и классов.
- Роль в RAG: `semantic_dictionary`
- Приоритет: средний

### 4.2 Referencing bSDD in IFC and IDS

- Source: buildingSMART Technical
- URL: `https://technical.buildingsmart.org/services/bsdd/referencing-bsdd-in-ids-and-ifc/`
- Зачем нужен:
  - помогает связать IFC, IDS и bSDD;
  - полезен для retrieval по `IfcClassification`, `IfcClassificationReference`, `IfcRelAssociatesClassification`.
- Роль в RAG: `cross_standard_guidance`
- Приоритет: средний

### 4.3 bSDD data structure

- Source: buildingSMART Technical
- URL: `https://technical.buildingsmart.org/services/bsdd/data-structure/`
- Зачем нужен:
  - полезен, если в RAG понадобятся словарные структуры классов, свойств и relations;
  - особенно важен для дальнейшего расширения knowledge graph.
- Роль в RAG: `semantic_dictionary_structure`
- Приоритет: низкий на первом этапе

## 5. Практическая стратегия отбора

Для первого ingestion этапа лучше брать только:

1. IFC 4.3 HTML docs
2. IFC4 official release docs
3. IFC2x3 official release docs
4. IFC4.3.x-development repo
5. IFC Implementation Guidance

bSDD и sample files лучше подключать вторым этапом, когда появится базовый retrieval по schema documentation.

## 6. Что не стоит делать на первом этапе

- Не смешивать официальную IFC-схему и неофициальные блоги в один индекс без source weighting.
- Не считать sample IFC files нормативным источником семантики.
- Не использовать только bSDD вместо IFC documentation: это разные по назначению источники.
- Не объединять chunk'и разных schema versions без явного поля `schema_version`.
