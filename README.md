# My-precious-experience
I'm coming to share my study experience,i almost take all the knowledge from the internet,And i know github such a perfect wet for anyone,so i try to use it and share my thought with more people

2026.11.23
Learning Goals
By June 2028, I aim to build the skills needed for Java backend and AI agent development, and complete a project that I can run, deploy, and explain clearly.
Learning Roadmap
1. Java fundamentals: Review object-oriented programming, collections, exceptions, generics, and basic concurrency to build a solid foundation for backend development.
2. Web and databases: Learn HTTP, REST APIs, and MySQL table design, indexes, and transactions. Understand how services receive requests and store data.
3. Spring Boot backend development: Learn Spring Boot, Spring MVC, and MyBatis. Build a campus services or task management API connected to MySQL.
4. Python and LLM APIs: Learn Python, FastAPI, and Pydantic. Connect to an LLM and handle structured outputs and streaming responses.
5. Agent tool calling: Let the model choose tools based on the user’s request. The application validates and executes those tool calls, then returns the results to the model.
6. Integration and engineering: Connect the Java backend and Python agent service through APIs. Learn testing, Git, Docker, and Linux.
7. RAG and workflows: Add knowledge retrieval, source citations, state management, and evaluation. Learn LangGraph, MCP, and multi-agent systems when they become useful.
8. Backend components as needed: Learn Redis and message queues based on project requirements, rather than adding technologies just to make the tech stack look bigger.
9. Internship preparation: Improve project documentation and demos. Review data structures, computer networks, operating systems, databases, and common Java/Spring concepts.

As a beginner, I often feel overwhelmed and unsure where to start. I know my general direction is Java backend and AI agent development, but I’m still figuring out the details and the right order to learn everything. I’ve been working out the roadmap step by step through conversations with GPT. I’ll add to it as I learn more.

2026.11.24
Today I started my journey of learning Java. I focused on sorting algorithms, got familiar with common collections including ArrayList, Set and Map, and gained a basic understanding of related data structures. I learned how these containers store and organize data, as well as their core features and usage scenarios. I will keep recording my learning progress here and consolidate my knowledge with more coding practice later.

2026.11.26
Today I delved into binary trees and red-black trees in data structures. I sorted out their underlying storage logic, as well as the node rebalancing and structure restructuring rules during data insertion. I found that their core design ideas share notable similarities with the B+ tree index storage structure adopted by the MySQL InnoDB engine, which I learned about previously when studying database knowledge.
In addition, I also studied the Set collection framework and the implementation principles of hash tables. I focused especially on the composite underlying structure of hash tables since JDK 8 — the combination of array, linked list and red-black tree — and its corresponding functional features.

2026.11.30
Today I went through the Java Collections Framework from the top down.

I started with the overall structure: Collection and Map are two parallel
hierarchies, not one containing the other. Collection splits into List (ordered,
duplicates allowed, index-based), Set (no duplicates), and Queue/Deque, while
Map holds key-value pairs. A key realisation was that most Set implementations
are thin wrappers around a Map — HashSet is just a HashMap using its keys,
TreeSet is a TreeMap using its keys.

Then I looked at List. ArrayList is backed by a plain Object[] but is not itself
an array: a Java array has a fixed length, so ArrayList fakes dynamic growth by
allocating a 1.5x larger array, copying everything across, and swapping the
reference. I also learned that capacity and size are different things, and that
the backing array is allocated lazily (defaulting to 10 on the first add), which
is why pre-sizing matters when the element count is known. LinkedList turned out
to be far less useful than textbooks suggest, because locating a position is
still O(n), and ArrayDeque is the better stack and queue.

For Set, I compared HashSet, LinkedHashSet and TreeSet: they differ in ordering
and in how duplicates are detected — hashCode plus equals for the hash-based
ones, and compare() == 0 for the tree-based one.

HashMap was the most detailed part. In JDK 8 it is an array plus linked lists
plus red-black trees. Capacity is always a power of two so that (n - 1) & hash
can replace modulo. The hash is spread with h ^ (h >>> 16) so high bits also
affect bucket selection. Collisions chain into a list, which treeifies at 8
nodes when the table holds at least 64 buckets, and reverts to a list at 6.
The load factor is 0.75, and resizing doubles the table using a low/high-bit
split. I also covered LinkedHashMap's access-order mode for LRU caches and
ConcurrentHashMap's shift from segment locks to per-bin locking.

Finally, TreeSet and TreeMap. The core insight is that TreeSet literally calls
TreeMap.put(element, PRESENT), so they share one red-black tree and one
O(log n) cost model. The differences are only in what they store: single
elements versus key-value entries, ordered by element versus ordered by key,
with duplicates judged by compare() rather than equals(). I compared their
APIs one by one — first/last, floor/ceiling, lower/higher, subSet/subMap —
and noted that range methods return live, left-inclusive right-exclusive views.
I finished with the pitfalls: compare() deciding equality, null handling under
natural ordering, keys needing to be mutually comparable, and put silently
overwriting values.

The practical conclusion: ArrayList plus HashMap covers most real code; order
only justifies switching to the Tree family when range or nearest-value queries
are actually needed.

2026.12.1
I’ve learned quite a lot today. I finished the Java Collections framework, including TreeMap and TreeSet. Then I went through exception handling in Java. I’m planning to start a project soon and learn Spring Boot along with MyBatis and other related frameworks. I feel like the knowledge I’ve learned hasn’t come together yet; I’ll only really understand it by building something hands-on.

2026.12.3
I’ve learned the basic syntax of Python. Bitwise operations are pretty interesting — AND, OR, left shift and right shift. Then I started working on an AI medical assistant project to try things out. Today I learned how to configure and pass interfaces, and I also found that Lombok’s @Data is really handy for generating setters and getters.