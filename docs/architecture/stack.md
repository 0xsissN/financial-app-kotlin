# Technology Stack

This document defines the initial technology stack for the application.

## Stack Overview

Component              Technology
---------------------- -----------------------------------------
Android and iOS        Kotlin Multiplatform (KMP)
UI                     Compose Multiplatform
Architecture           MVVM with Clean Architecture principles
Local database         Room (SQLite)
Cloud database         Supabase (PostgreSQL)
Authentication         Supabase Auth
Data synchronization   Kotlin synchronization service
Backend                Supabase APIs (initial implementation)
Code repository        GitHub

## Architecture Notes

### Kotlin Multiplatform

Use Kotlin Multiplatform to share application logic between Android and
iOS while keeping platform-specific code where necessary.

### Compose Multiplatform

Use Compose Multiplatform to build a shared user interface across
supported platforms. Platform-specific UI integrations may be
implemented when required.

### MVVM and Clean Architecture

Organize the application into clear responsibilities:

-   **Presentation:** Compose UI, ViewModels, and UI state.
-   **Domain:** Business rules, entities, and use cases. Keep this layer
    independent of frameworks.
-   **Data:** Repository implementations, data sources, and mappings
    between external data and domain models.

Use MVVM in the presentation layer. ViewModels expose observable UI
state and invoke domain use cases rather than accessing databases or
APIs directly.

### Local Database

Use Room with SQLite for persistent local storage. The local database
supports offline access and acts as the local source of data for the
application.

### Cloud Services

Use Supabase initially for:

-   PostgreSQL as the cloud database.
-   Supabase Auth for user authentication.
-   Supabase APIs for application data access.

Keep Supabase-specific implementation details behind data-source and
repository interfaces so the backend can be changed or extended later
without affecting the domain layer.

### Data Synchronization

Implement synchronization logic in Kotlin. The synchronization service
is responsible for coordinating local and cloud data, including:

-   Uploading locally created or modified data.
-   Downloading remote changes.
-   Handling offline operation and reconnection.
-   Managing synchronization state and failures.
-   Resolving data conflicts according to explicit application rules.

The synchronization strategy and conflict-resolution rules should be
documented as the application requirements become clearer.

### Code Repository

Host the source code in GitHub. Use version control for collaboration,
code reviews, issue tracking, and project documentation.

## Initial Technical Principles

1.  Keep business logic independent from UI frameworks and Supabase.
2.  Access local and remote data through repository interfaces.
3.  Design the application to support offline usage where required.
4.  Make synchronization reliable, observable, and safe to retry.
5.  Keep platform-specific implementations isolated from shared code.
6.  Treat this stack as the initial baseline; document and review any
    future technology changes.
