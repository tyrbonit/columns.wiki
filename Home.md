## Columns
#### от Michael Eisenbraun

Плагин Columns это простой способ создания HTML таблицы на основе JSON данных, которая обладают сортировкой, поиском и функцией пагинации. Всё, что вам нужно, так это предоставить данные, плагин Columns сделает все остальное.

### Установка

Подключите к вашей веб-странице jQuery библиотеку версии 1.7 или выше и файл плагина Columns: 

```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>
<script src="js/jquery.columns.min.js"></script>
```

Подключите готовую тему оформления Columns или создайте собственную

```
<link rel="stylesheet" href="css/classic.css">
```

Так как Columns создает все необходимые HTML-тэги динамически, то в HTML-коде необходимо только добавить пустой HTML-элемент, например,  `<div>` тэг, имеющий соответствующий id для инициализации.

```
<div id="columns"></div>
```

К конце, выполните инициализизацию Columns.

```
<script>
  $(document).ready(function() {
    var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}]; 
    $('#columns').columns({data:json});
  });
</script>
```
## Примеры использования
### Пример 1: Непосредственное использование данных
```
$('#example1').columns({
      data: [
          {'Emp. Number': 00001, 'First Name':'John', 'Last Name':'Smith' },
          {'Emp. Number': 00002, 'First Name':'Jane', 'Last Name':'Doe' },
          {'Emp. Number': 00003, 'First Name':'Ted', 'Last Name':'Johnson' },
          {'Emp. Number': 00004, 'First Name':'Betty', 'Last Name':'Smith' },
          {'Emp. Number': 00005, 'First Name':'Susan', 'Last Name':'Wilson' },
          {'Emp. Number': 00006, 'First Name':'John', 'Last Name':'Doe' },
          {'Emp. Number': 00007, 'First Name':'Bill', 'Last Name':'Watson' },
          {'Emp. Number': 00008, 'First Name':'Walter', 'Last Name':'Wright' }
      ]
  });
```
### Пример 2: Использование данных с внешнего источника
```
$.ajax({
      url:'data.json',
      dataType: 'json', 
      success: function(json) { 
          example2 = $('#example2').columns({
              data:json, 
          }); 
      }
  }); 
```
### Пример 3: Использование собственной схемы данных и шаблонов представления
```
$.ajax({
      url:'data.json',
      dataType: 'json', 
      success: function(json) { 
          example3 = $('#example3').columns({
              data:json,
              schema: [
                  {"header":"ID", "key":"id", "template":"000{{id}}"},
                  {"header":"Name", "key":"name"},
                  {"header":"Email", "key":"email", "template":'<a href="mailto:{{email}}">{{email}}</a>'},
                  {"header":"Gender", "key":"gender"}
              ]

          }); 
      }
  });
```
### Пример 4: Использование условных выражений
```
$.ajax({
      url:'data.json',
      dataType: 'json', 
      success: function(json) { 
          example4 = $('#example4').columns({
              data:json,
              schema: [
                  {"header":"ID", "key":"id", "template":"000{{id}}"},
                  {"header":"Name", "key":"name"},
                  {"header":"Email", "key":"email", "template":'<a href="mailto:{{email}}">{{email}}</a>'},
                  {"header":"Gender", "key":"gender", "condition":function(val) {return (val=="male");}}
              ]

          }); 
      }
  });
```
### Пример 5: Разрушение старой таблицы и создание новой
```
$.ajax({
        url:'data.json',
        dataType: 'json', 
        success: function(json) { 
            example5 = $('#example5').columns({
                data:json,
                schema: [
                    {"header":"ID", "key":"id", "template":"000{{id}}"},
                    {"header":"Name", "key":"name"},
                    {"header":"Email", "key":"email", "template":'<a href="mailto:{{email}}">{{email}}</a>'},
                    {"header":"Gender", "key":"gender"}
                ]

            }); 
        }
    });

    $('#example5Button').click(function() { 
        $('#example5').columns('destroy');

        $.ajax({
            url:'data.json',
            dataType: 'json', 
            success: function(json) { 
                example8 = $('#example8').columns({
                    data:json,
                    schema: [
                        {"header":"Name", "key":"name"},
                        {"header":"Email", "key":"email", "template":'<a href="mailto:{{email}}">{{email}}</a>'},
                        {"header":"Address", "key":"address"},
                        {"header":"City", "key":"city"},
                        {"header":"State", "key":"state"}
                        {"header":"Zip", "key":"zip"}
                    ]
                });
            }
        });
    });
```
## Опциональные параметры

Изменить способ создания таблицы можно путем передачи дополнительных параметров в объекте при инициализации плагина Columns.

Существует только один обязательный атрибут объекта инициализации - атрибут data, который должен быть массивом объектов (см. Пример выше). Все остальные атрибуты являются необязательными.

***
**conditioning** (Boolean)

_Default_: `true`
***
Если установлен в false, то функция кондиционирования по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе «Создание плагинов».
***
**data** (Object)
***
ОБЯЗАТЕЛЬНЫЙ. Представляет собой объект данных, используемых для построение таблицы.
```
 var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];
 
 $('#columns').columns({ 
   data: json
 });
```
***
**evenRowClass**(String)

_Default_: `'ui-table-rows-even'`
***
Это класс, который добавляется ко всем четным строкам внутри тела таблицы. (отсчет с 0)
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json, 
  evenRowClass: 'even-rows'
});
```
***
**oddRowClass**(String)

_Default_: `'ui-table-rows-odd'`
***
Это класс, который добавляется ко всем нечетным строкам внутри тела таблицы. (отсчет с 0)
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json, 
  oddRowClass: 'odd-rows'
});
```
***
**liveSearch** (Boolean)

_Default_: `true`
***
Если true, то результаты будут фильтроваться каждом при нажатии клавиш. Если false, то поиск не будет начинаться до тех пор, пока не будет нажата клавиша «enter».
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  liveSearch: false
});
```
***
**page** (Number)

_Default_: 1
***
Отображаемая страница

***
**pages** (Number)
***

Общее число страниц в таблице. По умолчанию плагин Columns автоматически рассчитывает количество страниц.
