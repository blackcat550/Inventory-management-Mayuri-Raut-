# Inventory-management-Mayuri-Raut-
Inventory management for ooo
# Inventory Manager

A console-based inventory CRUD application written in **C + C++**.

- The **C layer** (`src/inventory.c`) handles binary file I/O using `fread` / `fwrite` / `fseek`.  
- The **C++ layer** (`src/InventoryManager.cpp`, `src/main.cpp`) provides the interactive menu, input validation, and uses `std::vector` + `std::sort` for listing.

---

## Project Structure

```
.
├── include/
│   ├── inventory.h          # C struct (Item) + backend function declarations
│   └── InventoryManager.hpp # C++ class declaration
├── src/
│   ├── inventory.c          # C backend (binary file storage)
│   ├── InventoryManager.cpp # C++ class implementation
│   └── main.cpp             # Menu loop entry point
├── Makefile
├── CMakeLists.txt
└── README.md
```

---

## Build & Run

### Using Make (recommended)

```bash
# Build
make

# Run
./inventory

# Clean build artifacts and data file
make clean
```

### Using CMake

```bash
cmake -S . -B build_cmake
cmake --build build_cmake
./build_cmake/inventory
```

> **Requirements:** GCC ≥ 9 (or Clang ≥ 10) with C11 and C++17 support.

---

## Menu Options

| # | Action                          |
|---|---------------------------------|
| 1 | Add item                        |
| 2 | View item by ID                 |
| 3 | Update item                     |
| 4 | Delete item (soft delete)       |
| 5 | List all items (sorted by ID)   |
| 6 | List all items (sorted by name) |
| 7 | Exit                            |

---

## Data Persistence

All records are stored in **`inventory.dat`** (binary, fixed-size records).  
Deleted items are soft-deleted (`is_deleted = 1`) and never appear in views or lists.  
The file is created automatically on first run.

---

## Test Cases

- **TC-1 – Persistence across restarts**  
  Add items with IDs 1, 2, 3. Choose "Exit". Run the program again and select "List all". All three items still appear with the correct names, quantities, and prices.

- **TC-2 – Duplicate ID rejection**  
  Add an item with ID 5. Try to add another item with ID 5. The program prints a failure message and does **not** create a second record.

- **TC-3 – Update persists after restart**  
  Add item ID 10 (name "Widget", qty 50, price $1.99). Update it: name "Gadget", qty 100, price $3.49. Exit. Restart and view item 10 — the updated values are shown.

- **TC-4 – Soft delete removes from list and view**  
  Add items 20 and 21. Delete item 20. Select "List all" — only item 21 appears. Select "View item" for ID 20 — program reports "No active item found."

- **TC-5 – Input validation**  
  At the "Enter ID" prompt enter `-5`, then `0`, then `abc`. The program re-prompts each time with an error message and never crashes. Enter a valid positive integer to proceed normally.

---

## Design Notes

- `extern "C"` in `inventory.h` allows the C backend to be called from C++ without name-mangling issues.  
- Record position is computed as `index × sizeof(Item)` so `fseek` jumps directly to any record in O(1).  
- `std::vector<Item>` holds the in-memory snapshot for listing; `std::sort` with a lambda sorts by ID or name.
