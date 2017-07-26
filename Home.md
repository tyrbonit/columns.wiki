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

_Default_: `1`
***
Отображаемая страница

***
**pages** (Number)
***

Общее число страниц в таблице. По умолчанию плагин Columns автоматически рассчитывает количество страниц.

***
**paginating** (Number)

Default: true
***
Если false, то функция разбивки на страницы по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе «Создание плагинов».

***
**plugins** (Array)

Default: null
***
Список плагинов, который будет вызывать Columns. Дополнительные сведения см. В разделе «Плагины».

***
**query** (String)

Default: null
***
Если установлено, то будут фильтроваться данные только тех строк, значения которых соответствуют запросу.
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  query:'row2'
});
```
***
**reverse** (Boolean)

Default: false
***

Если True, то данные сортируются в обратном порядке, используется вместе с sortBy.

```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  sortBy: 'col2',
  reverse: true
});
```
***
**schema** (Array of Objects)

Default: null
***
Если установлено, то форматирует таблицу согласно схеме представления данных. Каждый объект элемента схемы должен содержать два атрибута: header (заголовок столбца) и key (соответствующий ключ атрибута данных). См. "Схема", для получения дополнительной информации.

```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  schema:[
      { "header":"Column 1","key":"col1"},
      { "header":"Column 2","key":"col2"}
  ]
});
```
***
**search** (Boolean)

Default: true
***

If true, the search box will be displayed. By default, the search box is true only during initialization. See Templating for more information.

***
**searchableFields** (Array of JSON keys)

Default: null
***

If set, the listed keys and there associated values will be searched. If null, all data is searchable.

```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  searchableFields: ['col1'],
  schema:[
    { "header":"Column 1","key":"col1"},
    { "header":"Column 2","key":"col2"}
  ]
});
```
***
**searching** (Boolean)

Default: true
***

If false, the default searching functionality will be disabled. This may be used to create custom functionality. See Create Plugins for more information.


***
**showRows** (Array of Numbers)

Default: [5, 10, 25, 50]
***

If set, displays a select box with each number as an option.

***
**size** (Number)

Default: 10
***

The number of rows to display per page.

***
**sortableFields** (Array of JSON keys)

Default: null
***

If set, the columns associated with the listed keys will be sortable. If null, all columns will be sortable.
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  sortableFields: ['col1'],
  schema:[
    { "header":"Column 1","key":"col1"},
    { "header":"Column 2","key":"col2"}
  ]
});
```
***
**sortBy** (String)

Default: null
***
If set, sort data by at that attribute key
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  sortBy: 'col2'
});
```
***
**sorting** (Boolean)

Default: true
***

If false, the default sorting functionality will be disabled. This may be used to create custom functionality. See Create Plugins for more information.

***
**templateFile** (String)

Default: null
***

The path to an external Mustache Template. If null, default template will be used. See Templating for more information.

```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  template: 'template/custom.mst'
});
```
***
**Schema** (Array of objects)
***
Schema is a blueprint for columns to build the table. With schema you can set column order and column header or even remove columns all together from the original data. Schema allows for templates to be create for row data, and conditional statements can be added to show only desired data.

Schema is an Array of Objects. Each object serves as a table column, and must contain a header and key attribute. The order in which the object are place in the array is the order that they will appear in the table. See below for additional information about the different options that can be applied to each schema object.

* condition (Function)

This is a condition that each column data must meet to be displayed. The function must return a Boolean.
```
var json = [{"col1":"1", "col2":"one"}, {"col1":"2", "col2":"two"}, {"col1":"3", "col2":"three"}];

$('#columns').columns({ 
  data: json,
  schema:[
      {"header":"Numbers","key":"col1", "condition":function(val) { return (val%2 != 0); /*only show odd numbers */ } },
      {"header":"Words","key":"col2"}
  ]
});
```
* header (String)

REQUIRED. The title for the column header.
```
var json = [{"col1":"1", "col2":"one"}, {"col1":"2", "col2":"two"}, {"col1":"3", "col2":"three"}];

$('#columns').columns({ 
  data: json,
  schema:[
      {"header":"Numbers","key":"col1"},
      {"header":"Words","key":"col2"}
  ]
});
```
* hide (Boolean)

If true, prevents the column from being display. The data within the object is still available to be used by other columns.
```
var json = [{"col1":"1", "col2":"one"}, {"col1":"2", "col2":"two"}, {"col1":"3", "col2":"three"}];

$('#columns').columns({ 
  data: json,
  schema:[
      {"header":"Numbers","key":"col1"},
      {"header":"Words","key":"col2", "hide": true}
  ]
});
```
* key (String)

REQUIRED. The corresponding data attribute key for this columns data.
```
var json = [{"col1":"1", "col2":"one"}, {"col1":"2", "col2":"two"}, {"col1":"3", "col2":"three"}];

$('#columns').columns({ 
  data: json,
  schema:[
      {"header":"Numbers","key":"col1"},
      {"header":"Words","key":"col2"}
  ]
});
```
* template (String)

The template allows for a row data to be customized by utilizing a Mustache template. All Mustache compatible syntax is available to the Schema Template.
```
var json = [{"col1":"1", "col2":"one"}, {"col1":"2", "col2":"two"}, {"col1":"3", "col2":"three"}];

$('#columns').columns({ 
  data: json,
  schema:[
      {"header":"Numbers","key":"col1", "template":"This is row {{#col1}}<strong>{{col1}}</strong>{{/col1}}."},
      {"header":"Words","key":"col2"}
  ]
});
```

