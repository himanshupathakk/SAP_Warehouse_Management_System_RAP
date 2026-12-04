# Smart Warehouse Management System – SAP RAP (ABAP Cloud)

A warehouse management application built with the **ABAP RESTful Application Programming Model (RAP)**
on the **SAP BTP ABAP Environment**. It manages products, suppliers, warehouses, stock movements and
purchase requests, with SAP Fiori Elements apps on top of OData V4 services.

Team project in the module *SAP ABAP and Cloud*, M.Sc. Applied Computer Science, SRH University (2026). Developed in Eclipse with
ABAP Development Tools (ADT) and exported with **abapGit** (package `ZS4D400_WHMS_RAP`).

![Product list report](docs/screenshots/02-product-list-report.png)

## Business objects

| Business object | Database table | What it manages |
|---|---|---|
| Product | `ZWHMS_PROD01` | Product master: name, type, category, price, currency, available quantity, reorder level, barcode, status |
| Supplier | `ZWHMS_SUP01` | Supplier master: contact person, e-mail, phone, address, status |
| Warehouse | `ZWHMS_WH01` | Warehouse master: name, type, city, capacity, manager, status |
| Stock movement | `ZWHMS_STK` | Stock transactions: product, warehouse, movement type, quantity, date, remarks |
| Purchase request | `ZWHMS_PUR` | Purchase requests: product, supplier, requested quantity, date, approver, status |

Each business object has its own **draft table** (`..._D`) for draft handling.

## RAP architecture

```
Database tables (ZWHMS_*) + data elements and domains
        │
Interface / root view entities   ZI_WHMS_* , ZR_WHMS_*   (CDS view entities)
        │
Projection views                 ZC_WHMS_*               (+ metadata extensions for the UI)
        │
Behavior definitions             managed, with draft, validations, determinations, actions
Behavior implementations         ZBP_* classes (ABAP)
        │
Service definitions              ZUI_WHMS_*_SRV
Service bindings                 ZUI_WHMS_*_UI           (OData V4 – UI)
        │
SAP Fiori Elements apps          List Report + Object Page
```

![Package overview](docs/screenshots/01-package-business-services.png)

## Features

- **Managed RAP business objects with draft:** create, edit, save and discard with draft tables;
  Edit, Activate, Discard, Resume and Prepare draft actions
- **Validations** in the ABAP behavior pools: `validateProduct`, `validateSupplier`, `validateWarehouse`,
  `validateStock` and `CheckSemanticKey`, for example:
  - product name must not be empty
  - quantity and price must not be negative
  - stock transaction date must not be empty or in the future
- **Determinations:** `generateStockID` and `generateRequestID` (automatic numbering such as `STK1000001`
  and `PUR1000001`), `setDefaultRemarks` and `getCities`
- **Value helps:** CDS value-help views for products, suppliers and warehouses
  (`ZI_WHMS_PRODUCT_VH`, `ZI_WHMS_SUPPLIER_VHE`, `ZI_WHMS_WAREHOUSE_VH`)
- **Associations** between stock movements / purchase requests and products, suppliers and warehouses
- **UI annotations** in metadata extensions: line items, field groups, facets and selection fields
- **Analytics:** a separate view `ZI_WHMS_VV01` with a service that shows total stock quantity per warehouse
- **ABAP Dictionary:** 22 data elements and 21 domains for clean, reusable field definitions

![Validation error](docs/screenshots/04-validation-quantity-negative.png)
![Automatic ID numbering](docs/screenshots/07-stock-id-numbering-determination.png)

## Clean core and development practices

- **ABAP Cloud only:** built on the SAP BTP ABAP Environment using released APIs, with no modifications of
  SAP standard code, so the extension stays upgrade-stable
- **Access control** (CDS authorization objects) for the business services
- **SAP object types and SAP object node types** for the business objects (5 each)
- **Version control with Git** via abapGit
- **Knowledge transfer document** created in ADT for the package
- Agile teamwork in sprints with daily stand-ups and a retrospective

## Fiori apps and OData services

| App | Service binding |
|---|---|
| Products | `ZUI_WHMS_PROD01_UI` |
| Suppliers | `ZUI_WHMS_SUP01_UI` |
| Warehouses | `ZUI_WHMS_WH01_UI` |
| Stock movements | `ZUI_WHMS_STK_UI` |
| Purchase requests | `ZUI_WHMS_PUR_UI` |
| Stock by warehouse | `ZUI_WHMS_VV01_UI` |

![Purchase requests](docs/screenshots/05-purchase-requests-list.png)
![Supplier value help](docs/screenshots/06-supplier-value-help.png)
![Stock quantity by warehouse](docs/screenshots/08-warehouse-stock-visualization.png)
![OData V4 service in Swagger UI](docs/screenshots/09-odata-v4-service-swagger.png)

## Development objects

![CDS data definitions and metadata extensions](docs/screenshots/10-cds-data-definitions-metadata-extensions.png)
![Behavior definitions](docs/screenshots/11-behavior-definitions.png)
![Database tables](docs/screenshots/12-database-tables.png)
![Validation code](docs/screenshots/14-validation-code.png)
![SAP object types, object node types and knowledge transfer document](docs/screenshots/15-sap-object-types-knowledge-transfer.png)

## How to import

1. Install **abapGit for Eclipse (ADT)** and connect to an SAP BTP ABAP Environment (trial) system.
2. Create the package `ZS4D400_WHMS_RAP` (or your own).
3. Link this repository with abapGit and **pull** the objects.
4. Activate all objects, then **publish** the service bindings.
5. Open a service binding, select an entity and click **Preview** to start the Fiori Elements app.

## Tech stack

ABAP Cloud · ABAP RESTful Application Programming Model (RAP) · CDS view entities · behavior definitions
and implementations · OData V4 · SAP Fiori Elements · SAP BTP ABAP Environment · Eclipse ADT · abapGit
