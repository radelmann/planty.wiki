# 🏗️ Architecture Overview

This document outlines the core architecture of Planty, a modular personal finance and productivity dashboard. The app is designed to be lightweight, local-first, and easily extensible over time.

# 🔧 High-Level Structure

Planty is composed of three main services, each running in its own container:

[React Frontend] ⇄ [Node/Express + Apollo Server Backend] ⇄ [PostgreSQL Database]
                                ⇡
                          [Plaid API]
# 📦 Components
Frontend Framework: React
Styling: Bootstrap (simple and responsive)
Data Layer: Apollo Client (GraphQL queries/mutations)

Responsibilities:
Display accounts, transactions, and budgets
Handle user authentication
Launch and manage Plaid Link
Future support for investments, to-dos, and more

Backend:
Platform: Node.js + Express
API: Apollo Server (GraphQL)
Responsibilities:
User authentication and JWT handling
Plaid public_token exchange and account linking
Fetch and normalize data from Plaid
Process and serve GraphQL requests
Interface with the PostgreSQL database

Database:
Engine: PostgreSQL

Tables:
users
linked_items
accounts
transactions
budgets
categories

Future Additions: investments, goals, todos, retirement_plans, etc.

# 🔐 Authentication
JWT-based custom auth

Auth tokens are stored client-side and validated on each GraphQL request
Users table stores hashed credentials for login

# 🔁 Plaid Integration
Used to link and sync bank, credit card, and investment accounts
Initial public_token exchange handled via secure backend endpoint
Access tokens stored in DB for authorized syncs

Uses:
/accounts/balance/get
/transactions/get
/investments/holdings/get (future)
/identity/get (optional)

# 🐳 Docker Architecture

Each service runs in its own container:
* planty-frontend: React dev server
* planty-backend: Express + Apollo Server
* planty-db: PostgreSQL with mounted volume
* Docker Compose will handle:
* Container orchestration
* Networking
* Shared environment variables

# 🛤️ Future Architecture Enhancements

* Hosting with SSL and domain (via Render, Railway, or Fly.io)
* Replace custom auth with Firebase or Auth0
* Add Redis for session caching or job queuing
* Background job service for periodic Plaid syncs
* Feature flag management