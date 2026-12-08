```dot
digraph d { rankdir=LR; node [shape=record, fontname="Helvetica"];
  n0 [label="{<p> NULL |<d> 7 |<n> }"];
  n1 [label="{<p>   |<d> 14 |<n> NULL}"];
  n0:n -> n1:d;
  n1:p -> n0:d [color="#c47f00"];
}
```
