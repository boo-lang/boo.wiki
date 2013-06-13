by Marcos Sanchez Provencio (see [this note](http://groups-beta.google.com/group/boolang/browse_frm/thread/fb1b766304f3365e)).

You need the [Npgsql](http://gborg.postgresql.org/project/npgsql/projdisplay.php) data provider (included with Mono).
```boo
import Npgsql

connectionString = "Server=tequila;Database=tutos;USER ID=marcos"
dbcon = NpgsqlConnection(connectionString)
dbcon.Open()
dbcmd = dbcon.CreateCommand()
sql = "SELECT firstname, lastname FROM employee"
dbcmd.CommandText = sql;
reader = dbcmd.ExecuteReader()
while reader.Read():
    FirstName = reader["firstname"]
    LastName = reader["lastname"]
    print "Name: $FirstName $LastName"
```
Compiling and running:
```boo
marcos@quina:~/src/boo/bin $ ./booc.exe -r:Npgsql.dll  ../examples/pruebaPostgreSQL.boo
marcos@quina:~/src/boo/bin $ ./pruebaPostgreSQL.exe
Name: Marcos Sanchez Provencio
Name: Ernesto Molina Carron
```
See also [Database Recipes](https://github.com/bamboo/boo/wiki/Database-Recipes) and [ADO.NET](https://github.com/bamboo/boo/wiki/ADO.NET) resources.