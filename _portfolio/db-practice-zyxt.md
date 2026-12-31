---
title: "Database Application Practice: Oilfield Workover Cost System"
excerpt: "Full-stack oilfield well workover cost management system built with SQL Server, ASP.NET Core (.NET 10) three-tier Web API, and Vue 3 + Element Plus + ECharts."
collection: portfolio
order: 8
category: coursework
period: "Spring 2026 · Course Project"
tags:
  - SQL Server
  - .NET 10 Web API
  - Vue 3 + ECharts
  - Triggers & RBAC
teaser: "/images/projects/db/zyxt-er-architecture.png"
teaser_alt: "Three-tier full-stack architecture and SQL Server ER relational schema diagram for the Oilfield Well Workover Cost Management System"
repo: "https://github.com/blossom-rt/db-practice-zyxt"
highlight: "8 SQL Tables · 6 FKs · Triggers/Views/Procs · .NET 10 + Vue 3"
---

Comprehensive course project for **Database Application Practice**, implementing an **Oilfield Well Workover Cost Management System (采油厂油水井作业成本管理系统)** from relational database design and T-SQL programmability through a complete .NET 10 + Vue 3 web application.

## Relational Schema & Database Programmability (SQL Server)

- **8 Normalized Tables**: Four master tables (`单位代码表`, `油水井表`, `施工单位表`, `物码表`), two transactional cost tables (`作业项目表` capturing budget/work/settlement/booking lifecycle and `材料费表` with composite PK `(单据号, 物码)`), plus `用户表` (SHA-256 hashed credentials & role) and `操作日志表` (audit trail).
- **Integrity Constraints**: Entity integrity (primary keys across all tables), 6 foreign-key constraints including `ON DELETE CASCADE` from `作业项目表` to `材料费表`, and user-defined `UNIQUE` / `CHECK` rules (`井别 IN ('油井','水井')`, non-negative budget/settlement/booking amounts).
- **Views, Triggers, Stored Procedures & Transactions**:
  - **Views**: `V_项目材料费` (multi-table join for cost queries) and `v_作业项目视图` (row-level operator read isolation).
  - **Triggers**: `Tri_Job_Insert` (`INSTEAD OF INSERT`) and `Tri_Job_Update` (`AFTER UPDATE`) automatically compute `结算金额 = 材料费 + 人工费 + 设备费 + 其它费用`; six `AFTER INSERT/UPDATE/DELETE` triggers record all table mutations into `操作日志表`.
  - **Stored Procedures & SQL Labs**: `Proc_Unit_Cost` aggregates budget, settlement, booking, and unsettled balances by unit and date range; T-SQL lab scripts also cover explicit `BEGIN TRY / COMMIT / ROLLBACK` transactions, cursors, index management, and database-level role/schema authorization.

## Three-Tier Web Application (.NET 10 + Vue 3)

- **Backend (`ZyxtApi`, C# / .NET 10)**: Clean **Controller → BLL → DAL** separation using parameterized ADO.NET (`SqlHelper`), atomic multi-table project+material batch creation (`POST /api/JobProject/with-materials`), JWT Bearer authentication with Admin vs. Operator RBAC (admins query base tables with full CRUD + audit logs; operators read through views only), global exception middleware, and Swagger UI.
- **Frontend (`Vue 3 + Vite 8 + Element Plus + ECharts`)**: 10 authenticated workspace views including KPI Dashboard, master-data CRUD modules, combined multi-filter workover queries, three-table material cost joins, **ECharts stacked bar & drill-down pie charts** (grouped by project, construction team, or budget unit with date filtering and CSV export), admin-only audit log viewer, and light/dark theme toggle.

## Visual Highlight

<figure class="project-figure">
  <img src="/images/projects/db/zyxt-er-architecture.png" alt="Three-tier architecture and SQL Server relational ER diagram showing 8 tables, foreign keys, views, triggers, and stored procedures" loading="lazy">
  <figcaption>End-to-end architecture of the Oilfield Well Workover Cost Management System: Vue 3 + ECharts frontend, ASP.NET Core (.NET 10) three-tier JWT API, and the 8-table SQL Server schema with cascading foreign keys, automatic cost-summation triggers, views, and audit logging.</figcaption>
</figure>

## Repository

SQL experiment scripts (`experiments/first`–`fifth` & `others`), .NET 10 backend, and Vue 3 frontend: [blossom-rt/db-practice-zyxt](https://github.com/blossom-rt/db-practice-zyxt).
