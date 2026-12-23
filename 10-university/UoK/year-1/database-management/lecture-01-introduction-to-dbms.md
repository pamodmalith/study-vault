---
author:
  - Pamod Malith
type: lecture
course: CTEC 11533 Database Systems
topic: Database system concepts and architecture (Part I)
date: 2026-12-23
tags: [database, dbms, year-1]
status: draft
---
# Lecture 01 - Introduction to DBMS

Lecturer: Dr. (Mrs.) Muditha Tissera

## Key idea (one sentence)
A DBMS keeps data and its description apart from application programs, which fixes many problems of file-based systems and gives data independence.

## Main points
### Databases (slides 3-6)
- A [[database]] is a collection of related data built for a purpose and a group of users.
- Usage (slide 5): universities, libraries, social media, telecom, online shopping, sales and manufacturing, banks, airlines, HR.
- Types by data (slide 6): numeric/textual, multimedia, spatial (GIS, Google Maps). The slide spells it "Spacial".

### DBMS (slides 7-9)
- A [[20-knowledge/databases/database-management-system|database-management-system]] is general-purpose software to create and maintain databases.
- Four functions: defining, constructing, manipulating, sharing.
- Examples (slide 9): Access, SQL Server, SQLBase, Teradata, MySQL (relational); DB2, Informix, Oracle 8i, Oracle Lite, PostgreSQL (object-relational).

### Storing data (slides 10-15)
- Manual: slow and cannot handle large volumes.
- [[file-based-processing]]: each program defines and manages its own data.
- Database approach: data descriptions are stored in the database, and the DBMS handles all access.

### Advantages (slides 16-23)
- Less redundancy, consistent data, program-data independence.
- Efficient access: large files, indexes, query optimisation.
- Integrity constraints and access control.
- Central data administration by professionals.
- Concurrent access, crash recovery, backup.
- Shorter application development time and more robust applications.
- Multiple user interfaces, complex relationships, more information (data analytics, warehousing, mining).

### When not to use a DBMS (slide 24)
- High cost, small data, limited disk or memory, single user, or no need for flexible querying, security, concurrency or recovery.

### Disadvantages (slide 41)
- Complexity, size, DBMS cost, hardware cost, performance issues, bigger impact of failure.

### Database types (slide 25)
- Relational, object-oriented, parallel, mobile, very large (VLDB), distributed, active (event-driven), NoSQL.

### Levels of abstraction (slides 26-40)
- [[three-schema-architecture]] (ANSI-SPARC): external, conceptual, internal.
- [[data-independence]]: logical and physical.

## Definitions / formulas
- **Database:** a logically coherent collection of data with a description of it, representing part of the real world (the *mini world*). (slide 4)
- **Metadata / data dictionary:** data about data. (slide 4)
- **DBMS:** software package to create and maintain computerised databases. (slide 7)
- **Program-data independence:** programs do not depend on how data is represented and stored. (slide 18)
- **Schema:** overall description of the database. (slide 32)

## Example
> **Added (not in slides):** at a university, the database holds students and marks. The DBMS lets a lecturer enter marks while students view only their own, and can reject a mark above 100.

```mermaid
flowchart LR
    S[Sales programs] --> D[DBMS]
    C[Contracts programs] --> D
    D --> DB[(Database + data dictionary)]
```
*Simplified from slide 15.*

> **Diagram, see slide 12:** order, accounting and payroll departments each keep their own files. Customer and inventory data appear in more than one place.

## Questions / I don't understand yet
- TODO
- To ask or check: slide 32 is titled "Three-Tier Architecture" but describes the three *schemas*. **Added (not in slides):** "three-tier" usually means client, application server and database server.

## Summary
File-based systems tie data to programs, causing duplication, inconsistency and costly maintenance. A DBMS stores data and metadata centrally and controls access. The three-schema architecture separates user views, logical structure and physical storage, so one level can change without disturbing the level above.

## Related
- [[database]]
- [[20-knowledge/databases/database-management-system]]
- [[file-based-processing]]
- [[three-schema-architecture]]
- [[data-independence]]
