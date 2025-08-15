
---

## 🔹 1. Timer Module

### **Features**
- **Loadable count value** via `ld` (load enable) and `din` (data in).
- **Two operating modes**:
  - **Single-shot mode** (`m=0`) — runs once and stops.
  - **Periodic mode** (`m=1`) — auto-reloads after reaching zero.
- **Start (`st`) control** to begin counting.
- **Pulse output** (`pulse`) when count reaches zero.
- **Asynchronous active-low reset**.

### **Ports**
| Port   | Direction | Width | Description |
|--------|-----------|-------|-------------|
| `c`    | Input     | 1     | Clock       |
| `r`    | Input     | 1     | Active-low reset |
| `st`   | Input     | 1     | Start signal |
| `ld`   | Input     | 1     | Load enable |
| `m`    | Input     | 1     | Mode (0 = single-shot, 1 = periodic) |
| `din`  | Input     | 8     | Initial count value |
| `pulse`| Output    | 1     | High when count reaches zero |

---

## 🔹 2. Nested Counter Module

### **Features**
- **Two-stage counting**:
  - **Inner counter**: counts 0 → 3.
  - **Outer counter**: counts 0 → 4, increments when inner counter finishes.
- **Trigger output (`o`)** when both counters reach max values.
- **Asynchronous active-low reset**.

### **Ports**
| Port   | Direction | Width | Description |
|--------|-----------|-------|-------------|
| `c`    | Input     | 1     | Clock       |
| `r`    | Input     | 1     | Active-low reset |
| `o`    | Output    | 1     | Output trigger |

---
