```dot
digraph l { rankdir=LR; node [shape=record, fontname="Helvetica"];
  h [shape=plaintext,label="head"];
  n0 [label="{<d> 20 |<n> }"];
  n1 [label="{<d> 10 |<n> NULL}"];
  h -> n0:d;
  n0:n -> n1:d;
}
```
