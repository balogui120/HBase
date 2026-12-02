# Guía Práctica de Apache HBase Shell

Este documento recopila de manera detallada y ordenada cada uno de los conceptos, reglas y comandos ejecutados durante la sesión práctica en la consola interactiva de **Apache HBase** (`hbase shell`).

---

## 1. Fundamentos Sintácticos de HBase Shell

La consola de HBase está desarrollada sobre un intérprete de **JRuby** (Ruby sobre la JVM). Por esta razón, el analizador léxico exige tres reglas fundamentales:

1. **Comillas simples obligatorias (`'...'`)**:
   - Todo identificador (nombres de tablas, familias de columnas, calificadores y valores) debe encerrarse entre comillas simples.
   - *Razón técnica:* Sin comillas, Ruby evalúa la palabra como una variable local o constante no definida (`NameError`).
   - *Ejemplo correcto:* `create 'usuarios', 'info'`
   - *Ejemplo incorrecto:* `create usuarios, info`

2. **Delimitador de columna (`'familia:cualificador'` / `'familia:columna'`):**
   - HBase no maneja columnas aisladas; cada dato pertenece a una familia física de columnas.
   - El formato es siempre `'familia:calificador'` (por ejemplo, `'personal:nombre'`, `'notas:bigdata'`).

3. **Separación de argumentos por comas (`,`):**
   - Los comandos funcionan como llamadas a métodos Ruby, por lo que los argumentos se separan con comas:
     $$\text{put 'tabla', 'rowkey', 'familia:columna', 'valor'}$$

---

## 2. Ciclo de Vida y Administración de Tablas

### 2.1. Listar tablas (`list`)
Comprueba las tablas registradas en el clúster.

```ruby
hbase(main):001:0> list
TABLE
0 row(s) in 0.0180 seconds
```
*Inicialmente no existen tablas registradas en el catálogo.*

---

### 2.2. Crear una tabla (`create`)
Crea una nueva tabla especificando su nombre y las familias de columnas (*Column Families*).

```ruby
hbase(main):002:0> create 'alumnos', 'personal', 'notas'
0 row(s) in 1.2300 seconds
=> Hbase::Table - alumnos
```
* **Nombre de la tabla:** `'alumnos'`
* **Familias de columnas:** `'personal'` y `'notas'` (cada una almacena físicamente sus celdas en archivos `HFile` separados dentro de HDFS).

Comprobación con `list`:
```ruby
hbase(main):003:0> list
TABLE
alumnos
1 row(s) in 0.0120 seconds
```

---

### 2.3. Inspeccionar metadatos (`describe`)
Muestra la configuración a bajo nivel de las familias de columnas.

```ruby
hbase(main):004:0> describe 'alumnos'
Table alumnos is ENABLED
alumnos
COLUMN FAMILIES DESCRIPTION
{NAME => 'personal', VERSIONS => '1', EVICT_BLOCKS_ON_CLOSE => 'false', 
 KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', 
 TTL => 'FOREVER', MIN_VERSIONS => '0', REPLICATION_SCOPE => '0', 
 BLOOMFILTER => 'ROW', COMPRESSION => 'NONE', BLOCKCACHE => 'true'}

{NAME => 'notas', VERSIONS => '1', ...}
2 row(s) in 0.0540 seconds
```

#### Parámetros clave de almacenamiento:
* **`Table alumnos is ENABLED`:** La tabla está activa y en línea para recibir operaciones de lectura y escritura.
* **`VERSIONS => '1'`:** Número máximo de versiones temporales conservadas por cada celda.
* **`TTL => 'FOREVER'`:** *Time To Live*; los datos no caducan automáticamente por antigüedad.
* **`BLOCKCACHE => 'true'`:** Activa la memoria caché en RAM de lectura (*BlockCache*) para acelerar lecturas aleatorias.
* **`BLOOMFILTER => 'ROW'`:** Filtro probabilístico de Bloom por fila para evitar búsquedas innecesarias en los `HFiles` de HDFS.
* **`COMPRESSION => 'NONE'`:** No utiliza algoritmos de compresión como Snappy o GZ en los bloques de almacenamiento.

---

## 3. Manipulación de Datos (CRUD)

### 3.1. Inserción y actualización (`put`)
En HBase las inserciones se realizan a nivel de celda individual.

```ruby
# Inserción de campos para el alumno 'alu_101'
hbase(main):005:0> put 'alumnos', 'alu_101', 'personal:nombre', 'Juan Perez'
hbase(main):006:0> put 'alumnos', 'alu_101', 'personal:edad', '22'
hbase(main):007:0> put 'alumnos', 'alu_101', 'notas:bigdata', '9.5'

# Inserción para un segundo alumno 'alu_102'
hbase(main):008:0> put 'alumnos', 'alu_102', 'personal:nombre', 'Maria Gomez'
hbase(main):009:0> put 'alumnos', 'alu_102', 'notas:bigdata', '10.0'
```

* **Naturaleza flexible (*sparse*):** Para la clave `'alu_102'` no se define la columna `personal:edad`. A diferencia de un RDBMS tradicional, esto no genera valores `NULL` ni desperdicia espacio en disco.

---

### 3.2. Lectura aleatoria puntual (`get`)

#### Consulta de la fila completa:
```ruby
hbase(main):010:0> get 'alumnos', 'alu_101'
COLUMN                CELL
 notas:bigdata        timestamp=1695841020, value=9.5
 personal:edad        timestamp=1695841010, value=22
 personal:nombre      timestamp=1695841000, value=Juan Perez
3 row(s) in 0.0230 seconds
```
Cada resultado expone la tupla fundamental `{RowKey, Columna, Timestamp, Valor}`.

#### Proyección de una columna específica:
```ruby
hbase(main):011:0> get 'alumnos', 'alu_101', {COLUMN => 'personal:nombre'}
COLUMN                CELL
 personal:nombre      timestamp=1695841000, value=Juan Perez
1 row(s) in 0.0150 seconds
```
Permite leer únicamente los bloques físicos requeridos sin transferir información innecesaria de otras columnas.

---

### 3.3. Exploración de rangos (`scan`)

#### Escaneo completo (*Full Table Scan*):
```ruby
hbase(main):012:0> scan 'alumnos'
ROW         COLUMN+CELL
 alu_101    column=notas:bigdata, timestamp=1695841020, value=9.5
 alu_101    column=personal:edad, timestamp=1695841010, value=22
 alu_101    column=personal:nombre, timestamp=1695841000, value=Juan Perez
 alu_102    column=notas:bigdata, timestamp=1695841050, value=10.0
 alu_102    column=personal:nombre, timestamp=1695841040, value=Maria Gomez
2 row(s) in 0.0340 seconds
```
Los registros aparecen ordenados lexicográficamente por su *RowKey*.

#### Escaneo por rango acotado:
```ruby
hbase(main):013:0> scan 'alumnos', {STARTROW => 'alu_101', STOPROW => 'alu_105', LIMIT => 10}
```
* **`STARTROW`**: Límite inferior **inclusivo** (`'alu_101'`).
* **`STOPROW`**: Límite superior **exclusivo** (`'alu_105'`, se detiene antes de esta clave).
* **`LIMIT`**: Trunca el resultado a un máximo de 10 filas devueltas.

---

### 3.4. Conteo de filas (`count`)
```ruby
hbase(main):014:0> count 'alumnos'
2 row(s) in 0.0450 seconds
=> 2
```
Cuenta el número de claves únicas en la tabla. *(Nota de rendimiento: en tablas grandes se recomienda usar `count 'tabla', CACHE => 1000` para leer por lotes y acelerar el proceso)*.

---

### 3.5. Eliminación de datos (`delete` vs `deleteall`)

#### Borrado de celda individual (`delete`):
```ruby
hbase(main):015:0> delete 'alumnos', 'alu_101', 'personal:edad'
0 row(s) in 0.0120 seconds
```
Elimina únicamente la celda especificada; las restantes columnas de `'alu_101'` permanecen intactas.

#### Borrado de fila completa (`deleteall`):
```ruby
hbase(main):016:0> deleteall 'alumnos', 'alu_102'
0 row(s) in 0.0180 seconds
```
Elimina todas las celdas y columnas pertenecientes a `'alu_102'`.

> **Mecanismo interno (*Tombstones*):** HBase no borra inmediatamente los datos en disco al ejecutar `delete`. En su lugar, escribe un marcador llamado **tombstone** que oculta el registro en las lecturas. El borrado físico definitivo se produce durante las tareas de compactación mayor (*Major Compactions*).

---

## 4. Procedimiento de Eliminación de Tablas (`disable` + `drop`)

En HBase una tabla activa no puede eliminarse directamente:

```ruby
hbase(main):017:0> drop 'alumnos'
ERROR: Table alumnos is enabled. Disable it first.
```

### Protocolo correcto:
1. **Paso 1: Desactivar la tabla (`disable`):**
   ```ruby
   hbase(main):018:0> disable 'alumnos'
   0 row(s) in 2.2400 seconds
   ```
   Cierra las regiones y asegura que no queden escrituras pendientes en memoria (*MemStore*).

2. **Paso 2: Borrar la tabla (`drop`):**
   ```ruby
   hbase(main):019:0> drop 'alumnos'
   0 row(s) in 0.4500 seconds
   ```
   Elimina las referencias en los metadatos y borra los archivos físicos en HDFS.

---

## 5. Manipulación Orientada a Objetos en HBase Shell

Dado que la consola ejecuta **JRuby**, es posible almacenar la instancia de una tabla en una variable local para manipularla mediante llamadas a métodos:

```ruby
# Creación y asignación directa a la variable 't'
hbase(main):020:0> t = create 'test_var', 'f'
0 row(s) in 1.0970 seconds
=> Hbase::Table - test_var

# Inserción directa (omitiendo el nombre de la tabla)
hbase(main):021:0> t.put 'r1', 'f:c1', 'valor_test'
0 row(s) in 0.0080 seconds

# Escaneo invocando el método del objeto
hbase(main):022:0> t.scan
ROW       COLUMN+CELL
 r1       column=f:c1, timestamp=1695841200, value=valor_test

# Gestión del ciclo de vida desde la variable
hbase(main):023:0> t.disable
hbase(main):024:0> t.drop
```

> **Consejo:** Para tablas que ya existen en el sistema, se puede obtener la referencia al objeto usando:
> ```ruby
> t = get_table 'nombre_de_la_tabla'
> ```