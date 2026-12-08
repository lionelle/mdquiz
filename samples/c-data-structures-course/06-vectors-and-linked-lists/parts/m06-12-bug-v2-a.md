```dot
digraph l { rankdir=LR; node [shape=record, fontname="Helvetica"];
  h [shape=plaintext,label="head"]; t [shape=plaintext,label="tail"];
  n0 [label="{<d> 10 |<n> NULL}"];
  n1 [label="{<d> 20 |<n> }"];
  h -> n0:d;
  t -> n1:d;
  n1:n -> n1:d;
}
```
