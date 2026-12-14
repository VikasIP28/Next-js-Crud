# NestJS CRUD API

A beginner-friendly CRUD API for managing products. Data is stored in memory, so it resets whenever the server restarts. No database setup is required.

## Requirements
- Node.js 20 or later
- npm

## Run on Windows PowerShell

```powershell
npm install
npm run start:dev
```

Server: `http://localhost:3000`

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/products` | Create a product |
| GET | `/products` | Get all products |
| GET | `/products/:id` | Get one product |
| PATCH | `/products/:id` | Update a product |
| DELETE | `/products/:id` | Delete a product |

### Create product

`POST http://localhost:3000/products`

```json
{
  "name": "Keyboard",
  "description": "Mechanical keyboard",
  "price": 2499.99
}
```

### Update product

`PATCH http://localhost:3000/products/1`

```json
{
  "price": 1999
}
```

### Test with PowerShell

```powershell
$body = @{
  name = "Keyboard"
  description = "Mechanical keyboard"
  price = 2499.99
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:3000/products" -Method Post -ContentType "application/json" -Body $body
Invoke-RestMethod -Uri "http://localhost:3000/products" -Method Get
```

## Project structure

```text
src/
  main.ts
  app.module.ts
  products/
    products.module.ts
    products.controller.ts
    products.service.ts
    dto/
      create-product.dto.ts
      update-product.dto.ts
```

## Notes
- DTO validation is enabled globally using `ValidationPipe`.
- `POST` and `PATCH` request bodies are validated.
- This starter uses an in-memory array, not MySQL or MongoDB.
