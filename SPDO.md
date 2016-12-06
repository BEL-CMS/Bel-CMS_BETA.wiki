# **Base de données :**

## Select:

> `$where = array(
>	`'name'  => 'id',
>	`'value' => $id
> `);`

* `$sql = New BDD();`
* `$sql->table('NOM DE LA TABLE');`
* `$sql->where($where); [VOIR SECTION WHERE]`
* `$sql->isObject(true or false); retourne les champs en tableau objet ou en simple tableau array() par défaut c'est true`
* `$sql->orderby(array(array('name' => 'NOM DU CHAMP exemple: id', 'type' => 'ASC or DESC')));`
* `$sql->queryOne(); or $sql->queryAll();`
* `$return = $sql->data;`

## Insert : 
exemple de données à insérer en BDD 

> `$data['hash_key'] = 'teste';`

* `$sql = New BDD();`
* `$sql->table('NOM DE LA TABLE');`
* `$sql->sqldata($data);`
* `$sql->insert();`

## Update:

> `$where = array(`
>	`'name'  => 'id',`
>	`'value' => (int) $id`
> `);`

* `$sql = New BDD();`
* `$sql->table('NOM DE LA TABLE');`
* `$sql->where($where);`
* `$sql->sqlData(array('options' => $options));`
* `$sql->update();`

## Delete

> `$where = array(`
>	`'name'  => 'id',`
>	`'value' => (int) $id`
> `);`

* `$sql = New BDD();`
* `$sql->table('NOM DE LA TABLE');`
* `$sql->where($where);`
* `$sql->delete();

## Count

> `$where = array(
>	`'name'  => 'id',
>	`'value' => $id
> `);`

* `$sql = New BDD();`
* `$sql->table('NOM DE LA TABLE');`
* `$sql->where($where);`
* `$sql->count();`
* `$return = $sql->data;`
* `return $return;`

## WHERE
Il existe plusieurs système pour le where

> `$where = array(`
>	`'name'  => 'id',`
>	`'value' => (int) $id`
> `);`

Ou

> `$where = array(`
>	`'name'  => 'id',`
>	`'value' => (int) $id`
>	`'op' => '>='`
> `);`

Ou where "manuel"

> `$where = "WHERE `text` LIKE '%JeRechercheunMotDansLeTexte%'";`

* `$sql->where($where);`