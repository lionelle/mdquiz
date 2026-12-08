```dot
digraph d { rankdir=LR; node [shape=record, fontname="Helvetica"];
  n0 [label="{<p> NULL |<d> 7 |<n> }"];
  n1 [label="{<p>   |<d> 14 |<n> }"];
  n2 [label="{<p>   |<d> 21 |<n> NULL}"];
  n0:n -> n1:d;
  n1:n -> n2:d;
  n1:p -> n1:d [color="#c47f00"];
  n2:p -> n1:d [color="#c47f00"];
}
```
