# LINQ

## Chain multiple LINQ queries instead of doing everything inside one query

LINQ does a fair bit of optimizing at runtime, and all this will be wasted if you do Where(p1==4 && p2==5).

## LINQ is lazy

If you do stuff like list.Where(a => a=1).First(), it will not query everything and only return one. It will optimize it before doing the query so the work would be the same as if you did list.First(a => a=1).

