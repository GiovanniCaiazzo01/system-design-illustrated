# System Design, Illustrated

**From one server to a distributed system — one limit, one solution, one trade-off at a time.**

An illustrated guide to the core ideas of system design. It starts with one server and one database, and adds a component only when a specific limit becomes visible. Each step explains the problem, the solution, and the cost of that solution.

👉 **[Read the guide](GUIDE.md)**

![System design decision loop](assets/01-system-design-decision-loop.png)

## What it covers

1. The purpose of system design
2. Start with one server and one database
3. Scale the application servers (vertical and horizontal)
4. Add a load balancer
5. Make the application servers stateless
6. Control database connections (connection pooling)
7. Scale database reads (indexes, read replicas, replication lag)
8. Cache expensive results (cache-aside, invalidation)
9. Use a queue and background workers
10. Split the data with sharding
11. Review the complete architecture
12. Select the correct solution
13. Use AI with engineering judgment
14. Engineering qualifications
15. Glossary

The guide contains 38 diagrams, a problem/solution/trade-off matrix, and a decision tree.

## Writing style

The text uses Simplified Technical English, based on the principles of [ASD-STE100](https://www.asd-ste100.org/): short sentences, active verbs, and consistent terms. This makes it easy to read for non-native English speakers. It is not a formally certified ASD-STE100 document.

## Credits

This guide is based on the video
[Think System Design & Architecture Like The Top 1% of Engineers](https://www.youtube.com/watch?v=EaXHfuHRWwg)
by Adrian ([JavaScript Mastery](https://www.youtube.com/@javascriptmastery)).
The examples and the teaching sequence come from the video.

This repository adds:

- A complete rewrite of the content in Simplified Technical English (ASD-STE100 principles).
- 38 original diagrams and charts.
- A problem / solution / trade-off matrix and a decision tree.
- An "Engineering qualifications" section with production caveats for each topic.
- A glossary of the technical terms.

## License

The text and diagrams are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You can share and adapt them for any purpose if you give appropriate credit.
