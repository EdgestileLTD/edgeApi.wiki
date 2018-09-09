# Содержание

- [Edgestile API](#Edgestile-API)
    - [Зоны](#Зоны)
        - [Получить список зон](#Получить-список-зон)
        - [Получить зону](#Получить-зону)

# Edgestile API
Класс управления сервисами Edgestile:
$api = new edgeApi($is_work = true, {api_id}, {hash_key});
$result = $api->loadAnswer({метод}, array(массив параметров));
Результат представлен в виде объекта 
```
if ($result->status == 'success') {
...
}
```
[Содержание](#Содержание)

## Зоны
### Получить список зон

```
$api = new edgeApi($is_work = true, {api_id}, {hash_key});
$result = $api->loadAnswer('getallzones', array());
Ответ:
{"ru": 1,"by": 209,....}
```
[Содержание](#Содержание)

### Получить зону


[Содержание](#Содержание)
