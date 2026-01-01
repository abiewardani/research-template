# Tools Comparison

| Tool | Engine | Pros | Cons | Notes |
| --- | --- | --- | --- | --- |
| **Google OR-Tools** | CP-SAT / Routing | Extremely flexible, huge community | Steep learning curve, Python wrapper can be slow | The "standard" choice |
| **Vroom** | pgRouting / mg | Very fast, specialized for VRP | Less flexible for custom constraints (e.g. 3D packing) | Good for standard use cases |
| **OptaPlanner** | Java / Drools | Good for continuous planning | Heavy JVM resource usage, complex setup | Enterprise grade |
