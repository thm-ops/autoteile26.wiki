# Database Schema (User)

The current planned database schema is an initial Version and focuses on the basic requirements needed for user management and authentication.

## User Table

The main entity is the User table, which is used for the login and authentication process. It stores the essential information required to uniquely identify users and enable secure access to the system (e.g., email and password hash).

## Purpose

The User table is the foundation for:

* User registration
* Login / authentication
* Basic identity management within the application

This schema is intentionally kept minimal and should be considered a first version. Future extensions are planned, such as relations to other entities (e.g., orders or carts).

<img width="267" height="338" alt="image" src="https://github.com/user-attachments/assets/1206ad98-e268-47f1-83a4-b32ec5368780" />
