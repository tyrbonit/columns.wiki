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

Если true, то появится поле поиска. По умолчанию полк поиска включено только во время инициализации. Дополнительную информацию см. В разделе «Шаблонизация».

***
**searchableFields** (Array of JSON keys)

Default: null
***

Если установлено, то поиск будет выполняться в значениях перечисленных ключей. Если значение null, то все данные доступны для поиска.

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

Если false, то функция поиска по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе «Создание плагинов».


***
**showRows** (Array of Numbers)

Default: [5, 10, 25, 50]
***

Если установлено, то отображается поле выбора количества отображаемых строк.

***
**size** (Number)

Default: 10
***

Количество отображаемых строк на странице.

***
**sortableFields** (Array of JSON keys)

Default: null
***

Если установлено, то столбцы, связанные с перечисленными ключами, будут сортируемыми. Если значение null, то все столбцы будут сортируемыми.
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
Если установлено, то данные сортируются по заданному ключу атрибута объекта данных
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

Если false, то функция сортировки по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе «Создание плагинов».

***
**templateFile** (String)

Default: null
***

Путь к внешнему Mustache шаблону. Если null, то используется шаблон по умолчанию. Дополнительную информацию см. В разделе «Шаблонизация».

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
Схема является основой плагина для построения таблицы. С помощью схемы можно задать порядок следования столбцов и заголовки столбцов или даже удалить столбцы вместе с исходными данными. Схема допускает использование шаблонов для создания представления данных в каждой строке, а также условных операторов для отображения только нужных данных.

Схема представляет собой массив объектов, каждый объект которого представляет собой столбец таблицы и обязательно должен содержать атрибуты header и key. Порядок расположения объектов в массиве соответствует порядку отображения столбцев в таблице. Ниже указана дополнительная информация о различных параметрах, которые могут применяться к каждому объекту схемы.

* condition (Function)

Это условие, согласно которому определяется видимость данных в столбце. Функция должна возвращать логическое значение.
```
var json = [{"col1":"1", "col2":"one"}, {"col1":"2", "col2":"two"}, {"col1":"3", "col2":"three"}];

$('#columns').columns({ 
  data: json,
  schema:[
      {"header":"Numbers","key":"col1", "condition":function(val) { return (val%2 != 0); /* Показывать только нечетные числа */ } },
      {"header":"Words","key":"col2"}
  ]
});
```
* header (String)

**ОБЯЗАТЕЛЬНЫЙ**. Заголовок столбца в строке заголовков таблицы.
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

Если true, скрывает столбец, но при этом данные объекта остаются доступными для использования другими столбцами.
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

**ОБЯЗАТЕЛЬНЫЙ**. Соответствующий ключ атрибута data, по которому отображаются данные в столбце.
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

Шаблон, позволяющий настраивать отображение данных в строке с использование синтаксиса шаблонов Mustache. Синтаксисы, совместимые с Mustache, также доступны для использования в шаблонах в схемы.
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

## Шаблонизация
Плагин Columns позволяет создавать пользовательские шаблоны с использованием системы шаблонов Mustache. Это позволяет разработчикам добавлять свои классы и создавать структуру в столбцах.

### Переменные представления

Если пользовательский шаблон не задан, будет использоваться шаблон по умолчанию. Переменные, которые передаются в шаблон, хранятся в объекте view. По умолчанию в this.view хранятся следующие переменные:

`prevPage`: The number of the previous page.

`nextPage`: The number of the next page.

`prevPageExist`: If true, there is a valid previous page.

`nextPageExists`: If true, there is a valid next page.

`resultRange`: The range of rows currently being displayed.

`tableTotal`: The total number of rows for the entire table.

`showRowsMenu`: Outputs the Show Rows select box.

`rows`: An object containing the rows data for the current page.

`headers`: An object containing the header data. Headers can be one of four possible states (sortable,notSortable,sortedUp,sortedDown)

`query`: The current query value, if any.

`search`: If true, the search box will be rendered. By default Columns will only render the search box once during initialization.

`table`: If true, the table will be rendered. Unlike the search box, the table is render each time the user calls for different data (i.e. next page, search, sort)

### Default Template