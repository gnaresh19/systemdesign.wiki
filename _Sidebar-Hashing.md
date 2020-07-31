## Consistent hashing


### What is consistent hashing

- It is a ring based architecture provides keys mapping to nodes.
- Evenly distributed keys to nodes
- Supports node addition or removal from the ring
- When a new node is added or a node is removed, only partial set of keys are redistributed among nodes.

### Questions
* How key redistribution happens when new node is added or removed from cluster ?
* How to address hot keys? 

### Must read
* https://medium.com/@dgryski/consistent-hashing-algorithmic-tradeoffs-ef6b8e2fcae8
* http://michaelnielsen.org/blog/consistent-hashing/
* https://dzone.com/articles/simple-magic-consistent
* http://highscalability.com/blog/2018/6/18/how-ably-efficiently-implemented-consistent-hashing.html
* https://www.acodersjourney.com/system-design-interview-consistent-hashing/

