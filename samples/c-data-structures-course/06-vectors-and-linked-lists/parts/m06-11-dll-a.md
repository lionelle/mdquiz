```dot
digraph d { rankdir=LR; node [shape=record, fontname="Helvetica"];
  a [label="{<p> NULL |<d> 10 |<n> }"]; b [label="{<p>  |<d> 20 |<n> }"]; c [label="{<p>  |<d> 30 |<n> NULL}"];
  a:n -> b:d; b:n -> c:d;
  b:p -> a:d [color="#c47f00"]; c:p -> b:d [color="#c47f00"]; }
```
