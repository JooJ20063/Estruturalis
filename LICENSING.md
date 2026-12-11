# Estruturalis Licensing

Estruturalis is a structural engineering software ecosystem composed of
independently distributed software products.

---

## Estruturalis Core

**Estruturalis Core** is free and open-source software distributed under
the **APACHE-2.0**.

The APACHE-2.0-covered Core includes the source code explicitly distributed
as part of the public Estruturalis Core repository.

Users of Estruturalis Core retain the rights granted by the APACHE-2.0,
including the rights to use, study, modify and redistribute the covered
software under the terms of that license.

---

## Commercial Modules

Estruturalis may provide optional commercial modules distributed
separately under proprietary licenses.

Commercial modules are independent software products and are not part
of the APACHE-2.0-licensed Estruturalis Core distribution unless explicitly
stated otherwise.

Commercial modules may require a paid license.

Their terms of use, support conditions, warranties, limitations and
distribution rights are defined separately for each product.

---

## Software Architecture and Licensing Boundary

Estruturalis Core and commercial modules are designed as separate
software products.

Commercial modules are intended to operate independently from
Estruturalis Core.

When multiple Estruturalis products are installed, they may interoperate
through mechanisms such as:

- native Estruturalis project files;
- documented data formats;
- inter-process communication (IPC);
- local application interfaces;
- import/export workflows.

This interoperability allows geometry, structural models, analysis
results and other project information to be exchanged between products
without requiring commercial modules to become part of the Estruturalis
Core codebase.

Each software product remains subject to its respective license.

---

## Native Project Files

Estruturalis products may share a common native project format, planned
under the `.etr` extension.

A project file may contain information used by multiple Estruturalis
products.

The use of a common project format does not imply that every application
capable of reading or writing that format is distributed under the same
software license.

Future project containers may include separate namespaces for Core and
module-specific data.

Conceptually:

```text
project.etr
│
├── manifest
├── model
├── analysis
├── results
└── modules
    ├── module-a
    └── module-b