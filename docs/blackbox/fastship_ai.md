# FastShip Shipping Fee

**Assumptions:** weight has 1 decimal place, distance is a whole number of km, and the discount applies to the total (weight fee + distance fee).

## 1. Equivalence Partitioning (EP)

| ID | Input | Partition | Type | Example | Expected |
|---|---|---|---|---|---|
| W1 | Weight | < 0.1 kg | Invalid | 0.0 | Reject |
| W2 | Weight | 0.1–1.0 kg | Valid | 0.5 | 50 |
| W3 | Weight | 1.1–5.0 kg | Valid | 2.5 | 100 |
| W4 | Weight | 5.1–10.0 kg | Valid | 7.0 | 200 |
| W5 | Weight | 10.1–20.0 kg | Valid | 15.0 | 350 |
| W6 | Weight | > 20.0 kg | Invalid | 25.0 | Reject |
| W7 | Weight | Non-numeric or empty | Invalid | "abc" | Error |
| D1 | Distance | < 1 km | Invalid | 0 | Reject |
| D2 | Distance | 1–50 km | Valid | 25 | +0 |
| D3 | Distance | 51–200 km | Valid | 120 | +50 |
| D4 | Distance | 201–500 km | Valid | 350 | +100 |
| D5 | Distance | > 500 km | Valid | 600 | +200 |
| D6 | Distance | Non-numeric or empty | Invalid | "abc" | Error |

## 2. Boundary Value Analysis (BVA) for Weight

| Boundary | Below | On | Above |
|---|---|---|---|
| Minimum 0.1 | 0.0 → Reject | 0.1 → 50 | 0.2 → 50 |
| 1.0 / 1.1 | 0.9 → 50 | 1.0 → 50, 1.1 → 100 | 1.2 → 100 |
| 5.0 / 5.1 | 4.9 → 100 | 5.0 → 100, 5.1 → 200 | 5.2 → 200 |
| 10.0 / 10.1 | 9.9 → 200 | 10.0 → 200, 10.1 → 350 | 10.2 → 350 |
| Maximum 20.0 | 19.9 → 350 | 20.0 → 350 | 20.1 → Reject |

## 3. Test Cases

| TC | Weight (kg) | Distance (km) | Member | Calculation | Expected (THB) | Technique |
|---|---|---|---|---|---|---|
| 01 | 0.0 | 100 | VIP | Below minimum | Reject | BVA (weight), EP (distance) |
| 02 | 0.1 | 1 | None | 50 + 0 | 50.00 | BVA (weight, distance) |
| 03 | 1.0 | 50 | VIP | (50 + 0) × 0.85 | 42.50 | BVA (weight, distance) |
| 04 | 1.1 | 51 | Regular | (100 + 50) × 0.95 | 142.50 | BVA (weight, distance) |
| 05 | 5.0 | 200 | VIP | (100 + 50) × 0.85 | 127.50 | BVA (weight, distance) |
| 06 | 5.1 | 201 | None | 200 + 100 | 300.00 | BVA (weight, distance) |
| 07 | 10.0 | 500 | Regular | (200 + 100) × 0.95 | 285.00 | BVA (weight, distance) |
| 08 | 10.1 | 501 | VIP | (350 + 200) × 0.85 | 467.50 | BVA (weight, distance) |
| 09 | 20.0 | 600 | Regular | (350 + 200) × 0.95 | 522.50 | BVA (weight), EP (distance) |
| 10 | 20.1 | 100 | None | Above maximum | Reject | BVA (weight), EP (distance) |
