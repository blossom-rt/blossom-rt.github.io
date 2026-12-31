---
title: "Book Management System"
excerpt: "Decoupled full-stack book catalog web application built with Spring Boot 3.5, MyBatis-Plus, MySQL 8, and Vue 3 + Vite 8 + Element Plus."
collection: portfolio
order: 6
category: systems
period: "Summer 2026 · Course Project"
tags:
  - Spring Boot 3
  - Vue 3
  - MyBatis-Plus
  - MySQL 8
teaser: "/images/projects/book/book-catalog-ui.png"
teaser_alt: "Book Management System Vue 3 and Element Plus catalog table with search, pagination, and CRUD controls"
repo: "https://github.com/blossom-rt/book-management"
highlight: "Spring Boot 3.5 + Vue 3 · 6 REST Endpoints · Paginated CRUD"
---

A decoupled full-stack **Book Management System** built during the sophomore summer semester to practice end-to-end Java + Vue web application engineering, RESTful API design, and database integration.

## Architecture & Stack

- **Backend**: Java 21, Spring Boot 3.5.16, MyBatis-Plus 3.5.16 (with pagination interceptor and `QueryWrapper`), Lombok, global CORS configuration, and a unified JSON response envelope (`{ code, msg, data }`).
- **Database**: MySQL 8 (`booksystem.t_book`) with reproducible SQL initialization and seed scripts (`db/init/init.sql`) storing book title, price, category, publication date, ISBN, author, and publisher.
- **Frontend**: Vue 3.5, Vite 8, Vue Router 4, Axios interceptors, and Element Plus 2 responsive admin layout (top header, left sidebar navigation, and 404 fallback routing).

## Key Features & REST API

- **Paginated Catalog & Search**: Server-side pagination (`GET /book/books?name=&pageNum=&pageSize=`) ordered by newest ID first, paired with fuzzy title search and one-click reset.
- **Create & Update Modals**: Unified Element Plus dialog form (`POST /book/books`, `PUT /book/books`) with category selector and date picker, plus single-record lookup (`GET /book/books/{id}`).
- **Single & Batch Deletion**: Row-level delete (`DELETE /book/books/{id}`) and multi-select batch deletion (`DELETE /book/books/batch`) guarded by confirmation prompts and empty-selection validation, accompanied by Apifox test specifications.

## Visual Highlight

<figure class="project-figure">
  <img src="/images/projects/book/book-catalog-ui.png" alt="Live Book Management System interface showing fuzzy search, action toolbar, paginated book table, and edit/delete controls" loading="lazy">
  <figcaption>Live Vue 3 + Element Plus book management workspace backed by Spring Boot 3.5 and MySQL 8, featuring fuzzy title search, action toolbar, paginated catalog table, and row-level edit/delete controls.</figcaption>
</figure>

## Repository

Source code, SQL initialization script, and Apifox endpoint test guide: [blossom-rt/book-management](https://github.com/blossom-rt/book-management).
