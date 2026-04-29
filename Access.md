# Access (Permissions)

## Overview

All users must have:

1. An enabled account
2. A valid session (non-expired)

Roles Hierarchy

1. Admin
2. Power User
3. User

Permissions are will be listed by lowest role to have access. Roles above will have access and roles below should not have access.

## Header

### Menu

| Option     | Role       |
|------------|------------|
| Admin      | Power User |
| Profile    | User       |
| Archive    | User       |
| Collection | User       |
| Support    | User       |
| About      | User       |
| Sign out   | User       |

### Header Components

| Feature         | Role      |
|-----------------|-----------|
| Search          | User      |
| Advanced Search | User      |
| Menu            | User      |

## Feature Permissions by Page

### Admin Page

| Feature                                | Role       |
|----------------------------------------|------------|
| User Management                        | Admin      |
| User Management -> Enable/Disable User | Admin      |
| Archive Import                         | Power User |
| Archive Import -> ISBN Import          | Power User |
| Archive Management                     | Power User |
| Archive Management -> Add Author       | Power User |
| Archive Management -> Add Book         | Power User |
| Archive Management -> Add Publisher    | Power User |
| Archive Management -> Add Exclusive    | Power User |
| Archive Management -> Edit Author      | Power User |
| Archive Management -> Edit Book        | Power User |
| Archive Management -> Edit Publisher   | Power User |
| Archive Management -> Edit Exclusive   | Power User |
| Archive Management -> Delete Author    | Admin      |
| Archive Management -> Delete Book      | Admin      |
| Archive Management -> Delete Publisher | Admin      |
| Archive Management -> Delete Exclusive | Admin      |

### Profile Page

| Feature                   | Role       |
|---------------------------|------------|
| General                   | User       |
| General -> Display Name   | User       |
| Appearance                | User       |
| Appearance -> Colour Mode | User       |
| Appearance -> Theme       | User       |

### Archive Page - read only page, requires User

| Feature            | Role       |
|--------------------|------------|
|                    |            |

### Collection Page (no features implemented yet)

| Feature            | Role       |
|--------------------|------------|
|                    |            |

### Search Results Page - read only page, requires User
| Feature            | Role       |
|--------------------|------------|
|                    |            |