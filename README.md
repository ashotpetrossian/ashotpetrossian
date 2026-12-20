# Hi, I'm Ashot Petrossian

**Software Engineer at Google** · Armenia

I enjoy building clean, well-tested systems software in **modern C++20/23** and **Python** — with a focus on asynchronous networking, concurrency, storage engines, algorithms, and interactive visual tools that make complex engineering concepts intuitive.

---

## Featured Projects

| Project | Highlights | Tech | CI |
| --- | --- | --- | --- |
| **[ChatRoom](https://github.com/ashotpetrossian/ChatRoom)** | Async multi-room chat platform with native multi-window Server Control Center & Client desktop apps, SQLite3 WAL history, and built-in RFC 6455 WebSocket mobile UI. | `C++23` · `Asio` · `SQLite3` · `Dear ImGui` · `WebSockets` | [![CI](https://github.com/ashotpetrossian/ChatRoom/actions/workflows/ci.yml/badge.svg)](https://github.com/ashotpetrossian/ChatRoom/actions/workflows/ci.yml) |
| **[REDIS](https://github.com/ashotpetrossian/REDIS)** | Mini-Redis server & CLI supporting the RESP2 wire protocol (`redis-cli` compatible), SQLite3 WAL persistence, TTL expiration, strings, lists, hashes, sets, and sorted sets. | `C++20` · `RESP2` · `SQLite3 WAL` · `Sockets` | [![CI](https://github.com/ashotpetrossian/REDIS/actions/workflows/ci.yml/badge.svg)](https://github.com/ashotpetrossian/REDIS/actions/workflows/ci.yml) |
| **[ThreadPool](https://github.com/ashotpetrossian/ThreadPool)** | Work-stealing thread pool with priority scheduling, live Dear ImGui real-time worker/queue monitor, GoogleTest suite, and animated concurrency walkthroughs. | `C++23` · `Concurrency` · `Dear ImGui` · `GTest` | [![CI](https://github.com/ashotpetrossian/ThreadPool/actions/workflows/ci.yml/badge.svg)](https://github.com/ashotpetrossian/ThreadPool/actions/workflows/ci.yml) |
| **[Algorithms](https://github.com/ashotpetrossian/Algorithms)** | Graph, string, dynamic programming, and network-flow algorithms in C++20 & Python with GoogleTest suites, an interactive pathfinding GUI, and animated SVG explainers. | `C++20` · `Python` · `Network Flow` · `GTest` | [![CI](https://github.com/ashotpetrossian/Algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/ashotpetrossian/Algorithms/actions/workflows/ci.yml) |
| **[Data-Structures](https://github.com/ashotpetrossian/Data-Structures)** | Generic header-only C++20 data structures (Segment Tree, Union-Find, Trie, AVL/RB trees, Heap, Skip List, LRU) with unit tests and animated SVG walkthroughs. | `C++20` · `Templates` · `GTest` · `SVG` | [![CI](https://github.com/ashotpetrossian/Data-Structures/actions/workflows/ci.yml/badge.svg)](https://github.com/ashotpetrossian/Data-Structures/actions/workflows/ci.yml) |
| **[fluentforge](https://github.com/ashotpetrossian/fluentforge)** | Local-first Cambridge-style American English coursebook (CEFR A2 → B1) with free-tier Gemini AI coaching and local SQLite persistence. | `AI` · `Gemini API` · `SQLite` · `Local-First` | — |

---

## Core Focus & Tooling

- **Languages:** Modern C++ (`C++20` / `C++23`), Python, TypeScript / Web
- **Systems & Networking:** Standalone Asio, TCP/HTTP/WebSockets, binary wire protocols, work-stealing concurrency, SQLite3 WAL
- **UI & Visualization:** Dear ImGui + GLFW (OpenGL3), interactive HTML/SVG technical explainers
- **Quality & CI:** CMake, GoogleTest, GitHub Actions across Linux & Windows with `ASan` / `UBSan` / `LSan` / `TSan`
