# ShipSmart

Same-day delivery planner for a local fulfillment center — **CPSC 335 Algorithm Engineering Final Project (Fall 2026)**. All dataset records are simulated.

**Live App:** https://cpsc-335-shipsmart-irvqunzmsb6rzx9zh4ygko.streamlit.app/

![ShipSmart Streamlit App](screenshot.png)

## Team & Roles
- **Kihyun Won** — Parts 1, 2, 3, 7 (`build_index`, `merge_sort`, `lower_bound`, `MinHeap`, `kmp_search`), Streamlit deployment, report benchmarks
- **Ian Hernandez** — Parts 4, 5 (`greedy_select`, `dp_select`)
- **Elias Zoreikat** — Parts 6, 8 (`bfs_reachable`, `dijkstra`, `mst_kruskal`, `tour_brute_force`, `tour_heuristic`), Big-O analysis

## Implemented Algorithms (`core.py`)
1. **Hash table lookup (`build_index`):** $O(n)$ expected indexing and duplicate detection.
2. **Divide & conquer (`merge_sort`, `lower_bound`):** $O(n \log n)$ stable sort and $O(\log n)$ binary search.
3. **Priority queue (`MinHeap`):** $O(\log n)$ binary min-heap with FIFO tie-breaking.
4. **Greedy loading (`greedy_select`):** $O(n \log n)$ value-to-weight van packing.
5. **Dynamic programming (`dp_select`):** $O(n \cdot C)$ exact 0/1 knapsack van packing.
6. **Graph algorithms (`bfs_reachable`, `dijkstra`, `mst_kruskal`):** Reachability with road closures, shortest paths, and minimum spanning tree.
7. **String matching (`kmp_search`):** $O(n + m)$ Knuth-Morris-Pratt search with overlapping matches.
8. **Route optimization (`tour_brute_force`, `tour_heuristic`):** Exact TSP solver and nearest-neighbor + 2-opt heuristic.

## Quick Start
```bash
pip install -r requirements.txt
streamlit run app.py          # launch the web app locally
python check_project.py       # verify all 8 parts pass (8/8 PASS)
python main.py --demo         # run the terminal demo