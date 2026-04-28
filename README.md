
# 🍽️ Dish Dash - Smart Meal Planning System

[![Status](https://img.shields.io/badge/Status-Academic%20Project-blue)]()
[![Design Patterns](https://img.shields.io/badge/Design%20Patterns-Factory%20%7C%20Observer%20%7C%20Strategy-green)]()
[![Architecture](https://img.shields.io/badge/Architecture-MVC-purple)]()

## 📌 Overview

Dish Dash is a comprehensive meal planning system that solves the classic "what to eat" dilemma by offering users two seamless pathways:

- **🥘 Cook at Home** - Get ingredients delivered from local grocery stores
- **🍕 Order Prepared** - Get ready-made meals from nearby restaurants

This repository contains complete software design documentation following IEEE standards.

## 🏗️ System Architecture
┌─────────────────────────────────────────────────────────────┐
│ Presentation Layer (UI) │
│ ASP.NET Core MVC • Bootstrap 5 • Razor Pages │
├─────────────────────────────────────────────────────────────┤
│ Business Logic Layer │
│ C# Services • Factory Pattern • Observer Pattern │
│ Strategy Pattern • LINQ │
├─────────────────────────────────────────────────────────────┤
│ Data Access Layer │
│ Entity Framework Core • Oracle SQL Database │
└─────────────────────────────────────────────────────────────┘

## 🎨 Design Patterns Implemented

| Pattern | Application | Benefit |
|---------|-------------|---------|
| **Factory** | Dynamic creation of GroceryOrder vs RestaurantOrder | Centralizes object creation logic |
| **Observer** | Real-time notifications to users, support, delivery | Loose coupling between modules |
| **Strategy** | Interchangeable payment methods (Credit Card, Wallet, Refund) | Modular payment logic |

## 📊 Key Deliverables

- ✅ 60+ page Software Requirements Specification (SRS)
- ✅ 50+ page Software Design Document (SDD)
- ✅ 11 UML Diagrams (Use Case, Sequence, Class, State Machine)
- ✅ Entity Relationship Diagram (ERD)
- ✅ Complete UI/UX Mockups (8 screens)
- ✅ Gantt Chart with 16-week timeline

## 🛠️ Technologies

**Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5, jQuery, Razor Pages

**Backend:** C#, ASP.NET Core MVC, LINQ, Entity Framework Core, RESTful APIs

**Database:** Oracle SQL, PL/SQL, Oracle SQL Developer

**Tools:** Visual Studio 2022, Postman, Git, GitHub, IIS Express

## 📁 Repository Structure
📈 Sample UML Diagrams Included

| Diagram Type | Description |
|--------------|-------------|
| Use Case | Login, Ordering, Payment, Delivery subsystems |
| Sequence | Change password, Enter/Retrieve information |
| Class | Domain classes with relationships |
| State Machine | Login interface, Order object states |
| Activity | Dual-path ordering flow |
| Component | High-level deployment architecture |

## 👥 Team Contribution

| Member | Role |
|--------|------|
| **Ameesha** | Lead Requirements, Design Class Diagrams, Sequence Diagrams, UI/UX Wireframes |
| Binli Han | ERD Design, Database Schema |
| Bruno Ribeiro | Use Case Diagrams, State Machine Diagrams |
| Harsh Katariya | Testing Documentation, Gantt Chart |
| Steven Ikharo | Technology Research, API Integration Spec |

## 🎯 Key Takeaways

- Designed enterprise-grade MVC architecture from requirements to deployment
- Applied 3 Gang of Four design patterns to solve real architectural problems
- Created comprehensive IEEE-standard documentation used by development teams
- Collaborated effectively in 5-person team across 16-week project lifecycle
