```dot
digraph l { rankdir=LR; node [shape=record, fontname="Helvetica"];
  h [shape=plaintext,label="head"];
  n0 [label="{<d> 10 |<n> }"];
  n1 [label="{<d> 20 |<n> }"];
  n2 [label="{<d> 30 |<n> NULL}"];
  h -> n0:d;
  n0:n -> n1:d;
  n1:n -> n1:d;
}
```
