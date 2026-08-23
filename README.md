# Inventory Management System

This repository contains a robust Inventory Management application built using Microsoft's Blazor framework[cite: 1]. It is designed to handle core inventory tracking, supplier management, and user session handling through a modern, component-based web interface[cite: 1].

## Core Features

The application is modularized into several key sections, offering a comprehensive suite of tools for inventory control[cite: 1]:
*   **Dashboard:** The primary landing page (`Home.razor`) providing a system overview[cite: 1].
*   **Product Management:** Dedicated interfaces to view and manage the product catalog (`Products.razor`)[cite: 1].
*   **Stock Tracking:** Modules designed for monitoring current stock levels and movements (`Stock.razor`)[cite: 1].
*   **Supplier Directory:** A section to maintain supplier records and related data (`Suppliers.razor`)[cite: 1].
*   **Integrated Assistant:** An AI or smart assistant feature embedded directly into the app (`Assistant.razor`)[cite: 1].
*   **Authentication & Settings:** Includes user login capabilities, session state management, and user preference bridges (`Login.razor`, `Settings.razor`)[cite: 1].

---

## Technology Stack

*   **Framework:** .NET / Blazor[cite: 1]
*   **Language:** C#[cite: 1]
*   **Styling:** Component-specific CSS isolation (e.g., `NavMenu.razor.css`, `MainLayout.razor.css`)[cite: 1]
*   **Configuration:** Handled via standard `appsettings.json` and `launchSettings.json` environments[cite: 1].

---

## Architecture & Structure

The codebase is organized to cleanly separate the user interface from the underlying business logic[cite: 1]:
*   **`Components/`**: Houses all visual elements, broken down into `Pages/` for routable views and `Layout/` for shared structural components like navigation menus and reconnect modals[cite: 1].
*   **`Inventory/`**: Encapsulates the core data handling, containing `InventoryModels.cs` for data structures, `InventoryStore.cs` for data operations, and dedicated services for managing app preferences and sessions[cite: 1].
