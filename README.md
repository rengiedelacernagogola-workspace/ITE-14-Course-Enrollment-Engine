# University Course Enrollment and Scheduling Engine (ITE 14)

Course project on search, sort, hash, and algorithmic reasoning (greedy vs divide-and-conquer), aligned with **ITE 14 Course Project.pdf**.

C implementation for searching, sorting, hashing, and algorithmic reasoning (Greedy vs. Divide-and-Conquer), aligned with CO2 (75%) and CO3 (25%).

## Team Roles
- **Role A (Search Architect) [GOGOLA]:** Linear/binary search and `chooseSearch` decision logic
- **Role B (Sort & Measure Engineer) [PALOMO]:** Insertion, merge, heap, and quick sort + instrumentation harness
- **Role C (Hash & Integration Lead) [BAQUERAN]:** Chaining hash table, collision/load-factor checks, module integration
- **Role D (D&C & Greedy Analyst) [NONAN]:** Scheduling subproblem in `schedule.c` and trade-off analysis

## Active program

All source lives in **`ITE 14 project src/`**:

| File | Role |
|------|------|
| `engine.h` | Boundary header: `Section`, `CmpCtx`, prototypes |
| `search.c` | Linear / binary search + `chooseSearch` |
| `sort.c` | Insertion, merge, heap, quick sort + counters |
| `hash.c` | Chaining hash table + probes / load factor |
| `schedule.c` | Greedy, D&C, earliest-start scheduling |
| `main.c` | Interactive driver + PDF measurement harness |
| `README.md` | Roles, build steps, complexity snapshot |

## Build and run

```powershell
cd "e:\ITE 14 Final Course Project\ITE 14 project src"
gcc -std=c99 -O2 -Wall -Wextra main.c search.c sort.c hash.c schedule.c -o enrollment.exe
.\enrollment.exe
```

- Interactive menu for catalog / enroll / search / sort / hash / timetable  
- **Menu 12** or `.\enrollment.exe --bench` for reproducible Part A–D measurement tables (`srand(14)`)
