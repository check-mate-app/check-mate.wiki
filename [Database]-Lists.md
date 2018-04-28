### table-name: lists

| id | name | done | owner |
|---|---|---|---|
|INTEGER|TEXT|INTEGER|TEXT|
|0| Uni-Proj|0|Vincent|
|1| Hausarbeiten|1|Vincent|
|2|Anderes|0|Tom|

### table-name: items

| id | content| done |
|---|---|---|
|INTEGER|TEXT|INTEGER|
|0|Einkaufen |1|
|1| Geld abheben |0|
|2| Mama besuchen |0|

### table-name: item_list_relation

| id | item_id| list_id|
|---|---|---|
|INTEGER|INTEGER|INTEGER|
|0|12|4|
|1| 13|2|
|2| 24|4|

item_id and list_id refer to the id column in items and lists tables