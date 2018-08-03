SQLX is file based SQL query with `system/database` module.

## 1. write query file

File: /storage/sqlx/gentleman.sqlx

```
select (a.value + b.value) as gentleman
     from mother a, father b where a.id = b.object_id and a.name = :aname
```

## 2. write SQLX code

File: /helper/gentleman.dbt.php

```
function coolguy() {
     $bind = array("aname" => "coolguy");
     $sql = get_bind_to_sqlx("gentleman", $bind);
     $rows = exec_db_fetch_all($sql, $bind);
     return $rows;
}
```

## 3. use this code

File: /route/gentleman.php

```
loadHelper("gentleman.dbt");
var_dump(coolguy());
```

## 4. check result

connect `hxxp://localhost/?route=gentleman` in your web browser.