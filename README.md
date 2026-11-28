# MovHex

Pathfinding engine in C (`gnu11`) for dynamic hexagonal grids, built under strict CPU and memory constraints.  
Scored full marks (`30L/30`) for runtime and memory efficiency — *Algorithms and Principles of Computer Science* (2024/2025), Politecnico di Milano.

### Problem Overview

- Offset-coordinate hexagonal grid ($R \times C$) with 6-way adjacency
- Per-cell exit costs (`0` = impassable, `1–100` = traversal cost)
- Up to 5 unidirectional air routes per cell
- Dynamic operations: `init`, `change_cost` (radial decay), `toggle_air_route`, `travel_cost`
- Full specification: [`docs/specifications.pdf`](docs/specifications.pdf)

### Implementation

Standard library only — no external dependencies.

- **Zero-allocation hot loop:** No `malloc`/`free` during pathfinding; neighbors are written into a static buffer.
- **Priority queue:** Custom binary min-heap ($O(\log V)$) with lazy deletion (skips already-settled nodes on pop).
- **Hex adjacency & fast path:** Computes 6-way neighbors directly in offset coordinates via `y & 1` (no cube conversion). Returns analytical distance in $O(1)$ on unmodified grids, falling back to Dijkstra otherwise.
- **Route cache:** Open-addressing hash table with quadratic probing for `travel_cost` queries ($O(1)$ on cache hit, invalidated on map updates).
- **Air routes:** Per-cell linked lists to minimize memory overhead on sparse grids, traversed alongside physical neighbors.

### Build & Run

```bash
make movhex
./movhex < test/input.txt
# CFLAGS = -Wall -Werror -std=gnu11 -O2 -ggdb -lm
```

### Testing

```bash
for f in test/*.txt; do
  ./movhex < "$f" | diff - "$f.result" && echo "PASS $f"
done
```

### Profiling

**Memory safety (Memcheck):**
```bash
valgrind --leak-check=full --track-origins=yes ./movhex < test/large.txt
```

**CPU & call graph (Callgrind / KCachegrind):**
```bash
valgrind --tool=callgrind --callgrind-out-file=/tmp/callgrind.out ./movhex < test/large.txt
kcachegrind /tmp/callgrind.out
```

**Cache behavior (Cachegrind):**
```bash
valgrind --tool=cachegrind --cachegrind-out-file=/tmp/cachegrind.out ./movhex < test/large.txt
```

### Tech Stack

C (`gnu11`), GNU Make, GDB, Valgrind, KCachegrind
