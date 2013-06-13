by Marcos Sanchez Provencio (see [this note](http://groups-beta.google.com/group/boolang/browse_frm/thread/fb1b766304f3365e)).
```boo
import System.Data.OracleClient

connectionString ="Data Source=rioja;User ID=system;Password=xxxx;"
dbcon = OracleConnection(connectionString)
dbcon.Open()
dbcmd = dbcon.CreateCommand();
sql = "SELECT nombre, descripcion from norna.dic_tablas"
dbcmd.CommandText = sql
reader = dbcmd.ExecuteReader()
while reader.Read():
    nombre = reader["nombre"]
    descripcion = reader["descripcion"]
    print "Tabla: $nombre Descripción: $descripcion"
```
To compile (from boo/bin):
```boo
 ./booc.exe -r:System.Data.OracleClient ../examples/pruebaOracle.boo
```
To run:
```boo
./pruebaOracle.exe
```
See also [Database Recipes](https://github.com/bamboo/boo/wiki/Database-Recipes/_edit) and [ADO.NET](https://github.com/bamboo/boo/wiki/ADO.NET) resources.