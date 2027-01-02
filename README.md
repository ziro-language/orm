# orm

Rows of your tables as objects of your classes, for [Ziro](https://github.com/ziro-language/Ziro). Conditions are written in SQL, a relation is read only when you ask for it, and every method's documentation shows the SQL it runs.

```
zi add orm
zi add mysql     # or: zi add sqlite, zi add postgres
```

It works with the databases of the packages `mysql` (MySQL and MariaDB), `sqlite` and `postgres`.

```zi
import Mysql.MySql;
import Orm.{BelongsTo, HasMany, Table, TableName};
import Std.Db.Db;

@TableName("customers")
class Customer {
    public int id = 0;
    public var string name = "";
    public var string? city;
    @HasMany("customer_id") public List<Order>? orders;
}

@TableName("orders")
class Order {
    public int id = 0;
    public var int customerId = 0;
    public var decimal total = 0;
    @BelongsTo("customer_id") public Customer? customer;
}

fn main(): Result<void> {
    Db db = try MySql::open("mysql://app:secret@127.0.0.1:3306/shop");
    Table<Customer> customers = new Table<Customer>(db);

    Customer ada = new Customer();
    ada.name = "Ada";
    try customers.save(ada);          // INSERT; ada.id is set now
    ada.city = "Lagos";
    try customers.save(ada);          // UPDATE

    string city = "Lagos";
    foreach (try customers.where("city = ${city}").orderBy("name").all() as c) Console::printLine(c.name);
    return Ok();
}
```

## Classes

A class is a plain class. It needs a constructor without parameters (or none) and a key.

A field is the column of the same name in snake case: `customerId` is `customer_id`. The table is the class's name in snake case, `OrderItem` for `order_item`. Labels say what differs:

| Label | Meaning |
| --- | --- |
| `@TableName("orders")` | the table, on the class |
| `@Column("usr_mail")` | the column |
| `@Key` | the primary key, when it is not `id` |
| `@Generated` | the database fills it, such as `created_at`: read, never written. Make the field nullable |
| `@NotStored` | no column at all |

A column that may be null needs a nullable field (`string? city`). An enum is stored as its number.

## Finding rows

```zi
try customers.find(5)                                  // Customer?, null when there is none
try customers.findOrFail(5)                            // Customer; the package web answers 404 when there is none
try customers.all()
try customers.where("city = ${city} AND id > ${last}").all()
try customers.where("id IN (${ids})").all()            // ids is a list
try customers.where("name LIKE ${"A%"}").first()
try customers.orderBy("name DESC LIMIT 10").all()
try customers.where("city = ${city}").count()
try customers.where("city = ${city}").exists()
try customers.orderBy("name").page(2, 20)              // Page<Customer>: items, total, number, size, pages
```

What you write in `where` and `orderBy` is SQL, with the database's column names. Values in `${...}` travel separately from the text, so they cannot change the query. A second `where` adds to the first with `AND`.

## Relations

A relation field is null until you load it.

```zi
List<Order> list = try orders.where("total > ${100}").load(Order::customer).all();
List<Customer> all = try customers.load(Customer::orders).all();
```

Check it before you use it, since it is also null when there is no such row:

```zi
foreach (list as o) {
    if (o.customer != null) Console::printLine(o.customer.name);
}
```

`Order::customer` is the field itself, so a wrong name does not compile. A second `load` can go on from the first: `customers.load(Customer::orders).load(Order::products)`.

| Label | For | Read with |
| --- | --- | --- |
| `@BelongsTo("customer_id") Customer? customer` | the row this one points to | a `LEFT JOIN` in the same query |
| `@HasOne("customer_id") Profile? profile` | the one row that points to this one | one more query |
| `@HasMany("customer_id") List<Order>? orders` | the rows that point to this one | one more query |
| `@ManyToMany("order_products") List<Product>? products` | rows joined by a table of pairs | one more query |

"One more query" is one for the whole result, however many rows it has. A `@BelongsTo` of a class that an earlier `load` read also takes one. After a load, a list without rows is empty, and a single object that does not exist stays null.

For `@BelongsTo`, `@HasOne` and `@HasMany` the column is the one that points to the other table. The class on that side needs a field for it, as `customerId` in `Order`. `@ManyToMany` expects the pair's columns to be the two class names with `_id` (`order_id`, `product_id`); otherwise name them: `@ManyToMany("pairs", mine: "order_ref", theirs: "product_ref")`.

## Storing

```zi
try customers.save(ada);                                        // insert when id is 0, else update
try customers.insert(ada);
try customers.update(ada);                                      // writes every column
try customers.delete(ada);
try customers.where("id = ${5}").set("city = ${"Kano"}");       // only this column; gives how many rows
try customers.where("city IS NULL").delete();
```

`set` and `delete` on a selection refuse to run without a `where`; `where("TRUE")` says that you mean every row. `save` stores the object alone, without the objects in its relation fields.

In a transaction, make the table from the `tx`:

```zi
try db.transaction(fn(tx) {
    Table<Order> orders = new Table<Order>(tx);
    try orders.save(order);
    return Ok();
});
```

## Your own SQL

Joins, groups and sums are written as SQL, into any class:

```zi
class CitySales { public string city = ""; public decimal total = 0; }

List<CitySales> sales = try (try db.query("""
    SELECT c.city, SUM(o.total) AS total
    FROM orders o JOIN customers c ON c.id = o.customer_id
    WHERE c.city IS NOT NULL
    GROUP BY c.city
    HAVING total > ${1000}
    """)).into<CitySales>();
```

When the conditions are known only while the program runs, `Query` puts them together:

```zi
Query q = new Query("SELECT * FROM products");
if (city != "") q.and("city = ${city}");
if (maxPrice != null) q.and("price <= ${maxPrice}");
q.append("ORDER BY price LIMIT 20");
List<Product> found = try (try db.query(q.sql())).into<Product>();
```

## Seeing the SQL

```zi
db.logQueries();
```

```
db    0.4 ms  2 rows    SELECT `id`, `name`, `city` FROM `customers` WHERE (city = 'Lagos') ORDER BY name
```

Every statement is written to stderr with its values, so keep it for development.

## Tables

The database leads: nothing changes a table unless you write the SQL.

**Migrations** are files in `migrations/`, numbered: `001_create_customers.sql`, `002_add_city.sql`. Each runs once.

```zi
foreach (try Migrations::run(db) as name) Console::printLine("ran " + name);
```

`pack = ["migrations"]` in `zi.toml` puts the files into the program that `zi build` makes, so that it needs no folder beside it.

Several programs can start at once: one runs the files while the others wait. MySQL cannot undo a `CREATE` or `ALTER`, so when a statement fails, those before it in the file have happened; the error names the statement. MySQL's triggers and procedures, whose bodies contain `;`, do not work in these files; SQLite's triggers and PostgreSQL's functions do.

With SQLite and PostgreSQL, a run that fails is undone as a whole.

In SQLite, foreign keys are not checked while the files run, because it changes a column by making the table anew, but at the end every row must point to one that exists. Two things to know when you write tables for it: the key is `id INTEGER PRIMARY KEY`, with exactly these words, and prices are best kept in a `TEXT` column (see the README of `sqlite`).

**A class from a table** that exists, to paste into a file:

```zi
Console::printLine(try ClassWriter::write(db, "customers", "Customer"));
```

**A check** for the start of the program, which names each field that does not fit its column:

```zi
try customers.check();
```

## Tests

```
zi test
cd database-tests
MYSQL_URL=mysql://app:secret@127.0.0.1:3306/test POSTGRES_URL=postgres://app:secret@127.0.0.1:5432/test zi test
```

The second runs on SQLite, and on MySQL and PostgreSQL when `MYSQL_URL` and `POSTGRES_URL` are there. It makes and drops tables whose names start with `orm_`, and one named `migrations`, so give it a database of its own.

## Licence

Apache 2.0, see [LICENSE](LICENSE).
