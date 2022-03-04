This is a case study about contributing to GPORCA. 

The issue is with the following query: 
```
DROP TABLE IF EXISTS dist_table;
DROP TABLE IF EXISTS replicated_table;

CREATE TABLE dist_table (a integer, b integer) DISTRIBUTED BY (a);
CREATE TABLE replicated_table (c integer) DISTRIBUTED REPLICATED;

CREATE INDEX idx ON dist_table(b);

INSERT INTO dist_table SELECT i, 10 from generate_series(1, 10)i;
INSERT INTO replicated_table VALUES (10);

set optimizer=on;
set optimizer_enable_hashjoin=off;
EXPLAIN ANALYZE SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
set optimizer=off;
EXPLAIN ANALYZE SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
SELECT b FROM dist_table WHERE b IN (SELECT DISTINCT c FROM replicated_table);
reset optimizer;
reset optimizer_enable_hashjoin;
```

GPORCA's result is:
```
 b
----
 10
 10
 10
 10
(4 rows)
```

Planner's result is:
```
 b
----
 10
 10
 10
 10
 10
 10
 10
 10
 10
 10
(10 rows)
```

NOTE: ORCA's JOIN output (specifically the number of rows) is undefined. The only relevant point is the number of rows is less than the number of planner rows.

Planner is correct and ORCA is wrong... but why?

# Derived Plan Properties and Required Plan Properties

Derived plan properties describe the state that a child leaves the result. Required plan properties are waht the parent (of the child) can accept as input. If the derived plan does not satisfy the required plan, then a motion must be introduced.

Let's say we have a three segment GPDB deployment. Let's walk through the query step-by-step (NOTE: The hash distribution here is arbitrary. All we can guarantee is that all rows with the same distribution key value will map to the same node):

## dist_table (on segment 1)
| a | b |
| - | - |
| 1 | 10 |
| 2 | 10 |
| 3 | 10 |

## dist_table (on segment 2)
| a | b |
| - | - |
| 4 | 10 |
| 5 | 10 |
| 6 | 10 |

## dist_table (on segment 3)
| a | b |
| - | - |
| 7 | 10 |
| 8 | 10 |
| 9 | 10 |
| 10 | 10 |

## replicated_table (on all segments)
| c |
| - |
| 10 |

## Semi-Join
We perform a semi-join on the non-distribution key (but it is the index key of the tables in the segments). The inner side is hash distributed and the outer side is tainted replicated. We can't make any guarantees about the distribution of the JOIN result (as the hash distribution key isn't the key used to JOIN, it is effectively random).

## ORCA's Mistake
ORCA passed through the outer side of the JOIN as the derived plan property. In this case, the inner side is random distributed and the outer side is tainted replicated (it is random distributed *with respect to the JOIN variable*). ORCA passed through the replicated distribution as the derived plan property, which declares that all nodes have the same result. This manifests itself as undercounting the number of rows by approximately 1/n (where n is the number of semgnets in the cluster).

## The Fix
ORCA now considers the tainted replicated case as a replicated case and propagates the inner child derived property as the derived property of the node (in this case, it is a random distribution).
