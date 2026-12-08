```dot
digraph d { rankdir=LR; node [shape=record, fontname="Helvetica"];
  n0 [label="{<p> NULL |<d> 10 |<n> }"];
  n1 [label="{<p>   |<d> 20 |<n> }"];
  n2 [label="{<p>   |<d> 30 |<n> }"];
  n3 [label="{<p>   |<d> 40 |<n> NULL}"];
  n0:n -> n1:d;
  n1:n -> n2:d;
  n2:n -> n3:d;
  n1:p -> n0:d [color="#c47f00"];
  n2:p -> n1:d [color="#c47f00"];
  n3:p -> n2:d [color="#c47f00"];
}
```
