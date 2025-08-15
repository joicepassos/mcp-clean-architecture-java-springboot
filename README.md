# InventorySales - MCP Server with Spring Boot & MySQL

This repository demonstrates a **Model Context Protocol (MCP) Server** for managing **inventory and sales**, built with **Java**, **Spring Boot**, **MySQL**, and **Clean Architecture**.

> ⚠ This project is for learning purposes only. It is **not** intended for production use.

---

## 🏗 Architecture

The project follows **Clean Architecture**, ensuring separation of concerns and maintainability.

```
src/
 ├── application/    # Use cases and orchestration logic
 ├── domain/         # Entities and pure business rules
 ├── infrastructure/ # Database, adapters, configurations, MCP integration
 └── interfaces/     # REST/WebSocket controllers for MCP tools
```

---

## 📂 Folder Structure

```plaintext
src/
 ├── application/
 │   ├── usecases/
 │   └── services/
 ├── domain/
 │   ├── entities/
 │   └── repositories/
 ├── infrastructure/
 │   ├── config/
 │   ├── adapters/
 │   ├── persistence/
 │   └── mcp/
 └── interfaces/
     ├── controllers/
     └── mcpHandlers/
```

---

## 🗄 Database Setup

This project uses **MySQL** with Docker Compose.  
Tables for products, sales, and inventory are created automatically.

**Run locally:**
```bash
docker compose up -d
```

**Access Adminer:**
- URL: http://localhost:8080  
- System: MySQL  
- Server: mysql  
- User: app  
- Password: app  
- Database: mcp_inventory_sales  

---

## 🔌 MCP Integration

The MCP server exposes tools that can be used by LLMs (e.g., Claude, ChatGPT) to interact with the database:

- `get_inventory_levels` → Returns current stock levels
- `create_sale` → Registers a new sale
- `generate_sales_by_day` → Produces sales reports

Communication follows the [official MCP specification](https://modelcontextprotocol.io/specification/).

---

## 📊 Example LLM Flow

1. User asks: *"Show me last week's sales"*
2. LLM calls `generate_sales_by_day` on the MCP server
3. MCP Server queries MySQL and returns structured data
4. LLM generates a natural language report or chart

---

## 📜 License
This project is licensed under the MIT License.
