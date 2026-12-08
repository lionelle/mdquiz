```dot
digraph d { rankdir=LR; node [shape=record, fontname="Helvetica"];
  a [label="{<p> NULL |<d> 10 |<n> }"]; b [label="{<p>  |<d> 20 |<n> NULL}"];
  a:n -> b:d; b:p -> a:d [color="#c47f00"]; }
```
