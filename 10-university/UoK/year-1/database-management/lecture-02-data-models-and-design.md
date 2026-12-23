---
author:
  - Pamod Malith
type: lecture
course: CTEC 11533 Database Systems
topic: Database system concepts and architecture (Part II)
date: 2026-12-23
tags: [database-systems]
status: draft
---
# Lecture 02 - Data models and database design

## Key idea (one sentence)
A good data model and a step-by-step design process turn user requirements into a database that a DBMS can store, protect and query.

## Main points
- A [[data-model]] says what data to store and how to organize it, as the user sees it (slide 3).
- There are conceptual and record-based logical [[types-of-data-models]] (slides 4-6).
- A good model is complete, simple, detailed, non-redundant, independent of hardware and software, and adaptable (slide 7).
- Poor design wastes space, misses data, is slow, gives wrong results and is hard to change (slide 8).
- [[database-users]] include designers, analysts, programmers, end users, the DA and the DBA (slides 9-12).
- The [[database-design-process]] has six steps (slides 13-20).
- The [[dbms-environment]] is hardware, software, data, procedures and people (slides 21-22).
- The [[dbms-components]] process queries and access stored data (slides 23-27).

## Definitions / formulas
| Term | Meaning | Slide |
|---|---|---|
| Data model | Focuses on what data is stored and how it is organized | 3 |
| Conceptual data model | Presents data close to how people see it (e.g. ER model) | 4 |
| Record-based logical model | Understandable to users, not far from how data is stored | 5 |
| Data Administrator (DA) | Manages the data resource: planning, standards, conceptual/logical design | 12 |
| Database Administrator (DBA) | Physical realization: implementation, security, integrity, performance | 12 |
| Metadata | Information about the structure and use of the data, kept in the data dictionary | 27 |

## Example
> [!info] Not from the slides (my illustration)
> A library wants a database. You first ask staff what they need (requirements), draw Books and Members in an ER model (conceptual), turn them into tables (logical), remove repeated data (refinement), add an index on book title (physical), and let members read but not edit records (security).

## Questions / I don't understand yet
- TODO
- Ask the lecturer: slide 9 lists conceptual and physical designers under "logical database designers", but slide 22 says "logical and physical". Which grouping is expected in the exam?
- The last slide says "lecture 01 - Part II", although this is filed as lecture 02.

## Summary
A data model describes data and its organization. Models are either conceptual or record-based logical. Design goes from requirements to conceptual, logical, refined, physical and security design. Different users have different roles, and the DBMS has parts such as the query processor, database manager and file manager.

## Related
- [[data-model]] - the base idea of this lecture
- [[database-design-process]] - how a model becomes a database
- [[dbms-components]] - the software that runs it
