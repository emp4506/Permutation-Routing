# Permutation-Routing

CSCI 667 group project on permutation bit routing.

In this project we compare how the naive bit-fixing, two-stage and hybrid algorithms deliver packets when the destinations form a random permutation.

### Naive bit-fixing

`naive_bit_fixing.ipynb` routes each packet by fixing the leftmost bit where its current node and destination differ

### Two Stage

`two_stage_bit_fixing.ipynb` routes each packet to a random node and then that random node to the final destination.

### Hybrid
`adaptive_bit_fixing.ipynb` routes each packet by fixing the leftmost bit unless congestion favors an alternative bit selected from up to two randomly sampled options.

### All algorithms plot the following metrics:

- Makespan vs n
- Average delivery time per packet vs n
- Queueing delay per packet
- Congestion over time in one run
