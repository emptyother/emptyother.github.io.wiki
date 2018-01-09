## Useful class attributes

Attributes | Description |
:---- | :---- |
Table | The real name of the table in the database. |


## Useful property attributes

Attributes | Description |
:---- | :---- |
Column | The real name of the column in the database. |
Key | Primary key |
ForeignKey("IdProperty") | Find the key for this value in the Property "IdProperty". |
Required(AllowEmptyStrings=true) | Property can't be null, but it can be an empty string |
MaxLength(i) | Max string length |

## Chain multiple LINQ queries instead of doing everything inside one query

LINQ does a fair bit of optimizing at runtime, and all this will be wasted if you do Where(p1==4 && p2==5).

## LINQ is lazy

If you do stuff like list.Where(a => a=1).First(), it will not query everything and only return one. It will optimize it before doing the query so the work would be the same as if you did list.First(a => a=1).

## Load related entities in query

If you want the values of related items, you need to include them. This also includes anything else from the same related table, so if your column have multiple references to a user table then all of them will be included even if you only specified one.

    M_d_exercises.Include(e => e.Createdby)