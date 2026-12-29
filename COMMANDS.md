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

### 3. Test 2: Order 2 Laptops (Expected: HTTP 200 - Confirmed)
```bash
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'
```

### 4. Test 3: Order 20 Laptops (Expected: HTTP 409 - Insufficient Stock)
```bash
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":20}'
```

### 5. Test 4: Order Unknown Product (Expected: HTTP 404 - Product Not Found)
```bash
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"camera","quantity":1}'
```

### 6. Test 5: Simulate Inventory Service Failure & Recovery
```bash
# Stop inventory service -> Expected: HTTP 503 Service Unavailable
sudo docker compose stop inventory-service
curl -i -X POST http://localhost:5000/order -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'

# Restart inventory service -> Expected: HTTP 200 Communication Restored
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

*(Note: If you copy from a browser that alters `.onrender.com` URLs, set the `URL` variable first or type the domain directly.)*

```bash
URL="https://onrender.com"

# 1. Order 2 Laptops (Expected: HTTP 200 - Confirmed)
curl -i -X POST "\$URL" -H "Content-Type: application/json" -d '{"product":"laptop","quantity":2}'

# 2. Order 20 Laptops (Expected: HTTP 409 - Insufficient Stock)
curl -i -X POST "\$URL" -H "Content-Type: application/json" -d '{"product":"laptop","quantity":20}'

# 3. Order Unknown Product (Expected: HTTP 404 - Product Not Found)
curl -i -X POST "\$URL" -H "Content-Type: application/json" -d '{"product":"camera","quantity":1}'
```
