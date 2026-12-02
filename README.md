# Algorithm Patterns · How & Solution

**รูปแบบอัลกอริทึม · วิธีคิดและโค้ดเฉลย**

The 86 algorithm problems of the data-structures-and-algorithms grader course, grouped by the 18 algorithms that solve them. Bilingual (English / ไทย).

**Read it online:** https://pornpipat-ketkaew.github.io/algorithm-patterns/

## What each algorithm page has

1. **How it works**, with a small diagram.
2. **Why it is correct**, a short proof.
3. **The pattern**: a code template whose parts are numbered ① ② ③ … The numbers mean the same thing on every problem of that algorithm.
4. **The map**: a table of how each problem fills those parts.
5. **Problem by problem**, easiest first: what is new compared with the previous problem, then the full solution with the lines of each numbered part tinted in the same colour.
6. **Traps**: the mistakes that cost points.

Every problem also has its own page (the technique, how it maps onto the problem, a step-by-step visualizer you can run on your own input, the traps and the solution), and the problems are also listed by course chapter (08 to 19).

## The algorithms

| family | algorithms |
|---|---|
| Searching | binary search · prefix sums |
| Counting & scanning | counting, hashing & sorting · one-pass scans (two pointers, sweep, Kadane) |
| Backtracking | generating sequences · search with pruning |
| Divide & conquer | divide & conquer |
| Greedy | greedy |
| Dynamic programming | 1-D recurrences · 2-D tables · knapsack & subset sums · designing the state |
| Graphs | storing a graph · BFS · DFS & components · Dijkstra · Bellman–Ford & Floyd–Warshall · minimum spanning tree |

## The solutions

C++ with fast input/output (no `printf`/`scanf`), clear names, and a comment on every loop saying what it runs over, in which direction, and why. Each one was compiled and tested against the samples, against a brute force or another independent check on random inputs, and on the largest inputs the limits allow.

## Layout

| path | contents |
|---|---|
| `docs/` | the built site (served by GitHub Pages) |
| `src/site/algos.py` | the 18 algorithms, their families and their problems, easiest first |
| `src/site/a/<slug>.md` | algorithm pages (EN and TH) |
| `src/site/p/<id>.md`, `src/site/c/` | problem pages and chapter pages |
| `src/site/sol/<id>/` | the exact solution files shown on the pages |
| `src/site/viz/` | step-by-step visualizers (engine in `src/site/assets/site.js`) |
| `src/site/t/<id>/run.sh` | tests for each solution |
| `src/code/` | starter files for the problems that come with one |

In an algorithm page, `{{prob:id}}` shows a problem card and `{{map:id [@file] 1=a-b,c 2=…}}` shows that problem's solution with the given lines tinted as part ①, ②, …

## Build and test

```sh
cd src/site
python3 build.py                     # needs Python markdown and pygments; writes ../../docs
bash t/<id>/run.sh                   # test one solution
node checkall.js                     # every page in EN and TH, every visualizer frame (needs Playwright)
node shot2.js index.html shot top    # screenshot (options: th, w=390, CSS selectors)
```
