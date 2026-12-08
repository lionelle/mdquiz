```dot
digraph l { rankdir=LR; node [shape=record, fontname="Helvetica"];
  h [shape=plaintext,label="head"]; a [label="{<d> 20 |<n> }"]; b [label="{<d> 10 |<n> NULL}"];
  h -> a:d; a:n -> b:d; }
```
