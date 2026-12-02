# Permutation-Routing

CSCI 667 group project on permutation bit routing.

In this project we compare how the naive bit-fixing, two-stage and hybrid algorithms deliver packets when the destinations form a random permutation.

### Naive bit-fixing

`naive_bit_fixing.ipynb` routes each packet by fixing the leftmost bit where its current node and destination differ

Plots:

- Makespan vs n
- Average delivery time per packet vs n
- Queueing delay per packet
- Congestion over time in one run
