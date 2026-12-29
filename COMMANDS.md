# Assignment 2: Demo & Verification Commands

## Part A: Local Docker Compose Execution & Testing

### 1. Build and Start Both Microservices
```bash
sudo docker compose up --build -d
sudo docker compose ps
sudo docker compose logs
```

### 2. Test 1: Check Inventory Directly (Port 5001)
```bash
curl -i http://localhost:5001/inventory/laptop
```

### 3. Test 2: Order 2 Laptops (Expected: HTTP 200 OK)
```bash
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'
```

### 4. Test 3: Order 20 Laptops (Expected: HTTP 409 Conflict)
```bash
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":20}'
```

### 5. Test 4: Order Unknown Product (Expected: HTTP 404 Not Found)
```bash
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"camera","quantity":1}'
```

### 6. Test 5: Simulate Inventory Service Failure & Recovery
```bash
# Stop inventory service -> Expected: HTTP 503 Service Unavailable
sudo docker compose stop inventory-service
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'

# Restart inventory service -> Expected: HTTP 200 OK
sudo docker compose start inventory-service
sleep 2
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'
```

### 7. Stop & Clean Up Local Containers
```bash
sudo docker compose down
```

---

## Part B: Live Render Cloud Demo (Works When Host PC Is Off)

**Live Order Service Endpoint:** `https://order-service-9155.onrender.com/order`

### 1. Order 2 Laptops (Expected: HTTP 200 OK)
```bash
curl -i -X POST https://order-service-9155.onrender.com/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'
```

### 2. Order 20 Laptops (Expected: HTTP 409 Conflict)
```bash
curl -i -X POST https://order-service-9155.onrender.com/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":20}'
```

### 3. Order Unknown Product (Expected: HTTP 404 Not Found)
```bash
curl -i -X POST https://order-service-9155.onrender.com/order -H "Content-Type: application/json" -d '{"product":"camera","quantity":1}'
```

### Cold Start Note
* Render free-tier instances spin down after 15 minutes of inactivity.
* The first request after idle time takes **30–50 seconds** to wake up both containers; subsequent requests respond immediately.

---

## Part C: Quick Viva Reference

| HTTP Status | Meaning | Test Case |
| :--- | :--- | :--- |
| **200 OK** | Order confirmed (`available >= quantity`) | Order 2 laptops |
| **400 Bad Request** | Invalid product or non-positive quantity | Empty/invalid JSON |
| **404 Not Found** | Product does not exist in inventory | Order `"camera"` |
| **409 Conflict** | Insufficient stock (`available < quantity`) | Order 20 laptops |
| **503 Service Unavailable** | Inventory Service unreachable / stopped | Stop `inventory-service` |

* **Local Ports:** Order Service = `5000`, Inventory Service = `5001` (internal Docker DNS: `http://inventory-service:5001`).
* **Cloud Ports:** Dynamic `$PORT` (default `10000`) routed over HTTPS (`443`), connected via `INVENTORY_URL`.
