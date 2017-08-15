# Плагин Columns
#### от Майкла Эйзенбрауна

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

К конце, выполните инициализацию Columns.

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
Если установлен в false, то функция кондиционирования по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе [«Создание плагинов»](#Создание-плагинов).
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
Если false, то функция разбивки на страницы по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе [«Создание плагинов»](#Создание-плагинов).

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

Если true, то появится поле поиска. По умолчанию поле поиска включено только во время инициализации. Дополнительную информацию см. В разделе [«Шаблонизация»](#Шаблонизация).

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

Если false, то функция поиска по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе [«Создание плагинов»](#Создание-плагинов).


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

Если false, то функция сортировки по умолчанию будет отключена. Данную опцию можно использовать для создания пользовательских функций. Дополнительные сведения см. В разделе [«Создание плагинов»](#Создание-плагинов).

***
**templateFile** (String)

Default: null
***

Путь к внешнему Mustache шаблону. Если null, то используется шаблон по умолчанию. Дополнительную информацию см. В разделе [«Шаблонизация»](#Шаблонизация).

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

Если пользовательский шаблон не задан, то будет использоваться шаблон по умолчанию. Переменные, которые передаются в шаблон, хранятся в объекте view. По умолчанию в this.view хранятся следующие переменные:

`prevPage`: Номер предыдущей страницы.

`nextPage`: Номер следующей страницы.

`prevPageExist`: Если true, то существует предыдущая страница.

`nextPageExists`: Если true, то существует следующая страница.

`resultRange`: Диапазон строк, отображаемых в настоящее время.

`tableTotal`: Общее количество строк для всей таблицы.

`showRowsMenu`: Выводит окно выбора строк.

`rows`: Объект, содержащий данные строк для текущей страницы.

`headers`: Объект, содержащий данные заголовка. Заголовки могут быть в одном из четырех возможных состояний (sortable,notSortable,sortedUp,sortedDown)

`query`: Текущее значение запроса, если оно есть.

`search`: Если true, то поле поиска будет отображаться. По умолчанию столбцы будут отображать поле поиска только при инициализации.

`table`: Если true, то таблица будет отображаться. В отличие от окна поиска, таблица визуализируется каждый раз, когда пользователь вызывает разные данные (т.е. при переходе на следующую страницу, при поиске, сортировке)

### Шаблон по умолчанию
```
<!-- Поле поиска: Отображается только если опция search в true --> 

{{#search}}
<div class="ui-columns-search">
  <input class="ui-table-search" placeholder="Search" type="text" name="query" data-columns-search="true" value="{{query}}" />
</div>
{{/search}}

<!-- /Поле поиска--> 


<!-- Таблица Columns: Отображается только если опция table в true --> 

{{#table}}
<div class="ui-columns-table" data-columns-table="true">
  <table class="ui-table">

    <!-- Заголовки таблицы Columns: Заголовки имеют 4 возможных состояния - sortable (сортируемый), notSortable (не сортируемый), sortedUp (отсортирован вверх), sortedDown (отсортирован вниз) -->
    <thead>
      {{#headers}} 
        {{#sortable}}
          <th class="" data-columns-sortby="{{key}}">{{header}}</th>
        {{/sortable}}

        {{#notSortable}}
          <th class="" data-columns-sortby="{{key}}">{{header}}</th>
        {{/notSortable}}

        {{#sortedUp}}
          <th class="ui-table-sort-up" data-columns-sortby="{{key}}">{{header}} <span class="ui-arrow">▲<</span>/th>
        {{/sortedUp}}

        {{#sortedDown}}
          <th class="ui-table-sort-down" data-columns-sortby="{{key}}">{{header}} <span class="ui-arrow">▼</span></th>
        {{/sortedDown}} 
      {{/headers}}  
    </thead>
    <!-- Заголовки таблицы Columns -->

    <!-- Тело таблицы Columns: Столбцы таблицы визуализируются за пределами данного шаблона  -->
    <tbody>
      {{#rows}}
        {{{.}}}
      {{/rows}}
    </tbody>
    <!-- Тело таблицы Columns  -->

  </table>


  <!-- Средства управления Columns -->
  <div class="ui-table-footer">
    <span class="ui-table-show-rows">Show rows: {{{showRowsMenu}}}</span> 
    <span class="ui-table-results">Results:
      <strong>{{pageRange.start}} – {{pageRange.end}}</strong> of
      <strong>{{tableTotal}}</strong>
    </span> 
    <span class="ui-table-controls">
      {{#prevPageExists}} 
        <span class="ui-table-control-prev" data-columns-page="{{prevPage}}">
          <img src="images/arrow-left.png">
        </span>
      {{/prevPageExists}}

      {{^prevPageExists}}
        <span class="ui-table-control-disabled">
          <img src="images/arrow-left.png">
        </span>
      {{/prevPageExists}}       

      {{#nextPageExists}}
        <span class="ui-table-control-next" data-columns-page="{{nextPage}}">
          <img src="images/arrow-right.png">
        </span>
      {{/nextPageExists}}

      {{^nextPageExists}}
        <span class="ui-table-control-disabled">
          <img src="images/arrow-right.png">
        </span>
      {{/nextPageExists}}
    </span>
  </div>
  <!-- Средства управления Columns  -->

</div>
{{/table}}

<!-- Таблица Columns -->
```

## API
### **create**

Этот метод создает таблицу Columns по требованию.

Внешний вызов:
```
$('#columns').columns('create');
```
Для вызова изнутри плагина используется this.create().

### **destroy**

Этот метод уничтожает и удаляет из DOM все данные Columns, связанные с селектором. Этот метод необходим для повторной инициализации Columns.

Внешний вызов:
```
$('#columns').columns('destroy');
```
Для вызова изнутри плагина используется this.destroy().

### **getObject**

Этот метод возвращает Columns объект

Внешний вызов:
```
var columns_object = $('#columns').columns('getObject');
```
Для вызова изнутри плагина используется this.

### **getPage**

Этот метод возвращает текущую страницу таблицы.

Внешний вызов:
```
var current_page = $('#columns').columns('getPage');
```
Для вызова изнутри плагина используется this.page.

### **getQuery**

Этот метод возвращает текущий поисковый запрос.

Внешний вызов:
```
var search_query = $('#columns').columns('getQuery');
```
Для вызова изнутри плагина используется this.query.

### **getRange**

Этот метод возвращает текущий диапазон страниц таблицы. Диапазон возвращается как объект.

Внешний вызов:
```
var range = $('#columns').columns('getRange');
```
Для вызова изнутри плагина используется this.range.

### **getRows**

Этот метод возвращает текущие строки на странице таблицы. Строки возвращаются как массив.

Внешний вызов:
```
var rows = $('#columns').columns('getRows');
```
Для вызова изнутри плагина используется this.rows.

### **getTemplate**

Этот метод возвращает Mustache шаблон Columns.

Внешний вызов:
```
var template = $('#columns').columns('getTemplate');
```
Для вызова изнутри плагина используется this.template.

### **getThead**

Этот метод возвращает thead таблицы. Thead возвращается как массив.

Внешний вызов:
```
var thead = $('#columns').columns('getThead');
```
Для вызова изнутри плагина используется this.thead.

### **getTotal**
Этот метод возвращает целое число текущего итога таблицы. Примечание: является итоговым значением после применения фильтров и условий.

Внешний вызов:
```
var total = $('#columns').columns('getTotal');
```
Для вызова изнутри плагина используется this.total.

### **getView**

Этот метод возвращает объект view, который был использован для визуализации Mustache шаблона.

Внешний вызов:
```
var columns_view = $('#columns').columns('getView');
```
Для вызова изнутри плагина используется this.view.

### **gotoPage(int)**

Этот метод принимает целое число и, если страница существует, изменяет текущую страницу таблицы. Примечание: возвращается false, если страница не существует.

Внешний вызов:
```
$('#columns').columns('gotoPage', 3);
```
Для вызова изнутри плагина используется this.gotoPage(3).

### **pageExists(int)**

Этот метод принимает целое число и проверяет, существует ли страница в текущей таблице. Возвращает логическое значение. Примечание: страницы начинаются с 1.

Внешний вызов:
```
var page_exists = $('#columns').columns('pageExists', 3);
```
Для вызова изнутри плагина используется this.pageExists(3).

### **resetData**

Этот метод сбрасывает данные в исходное состояние и возвращает результат.

Внешний вызов:
```
$('#columns').columns('resetData');
```
Для вызова изнутри плагина используется this.resetDate().

### **setMaster(Array)**

Этот метод перезаписывает объект основных данных и требует массив. Этот метод будет использоваться для отображения новых данных после инициализации.

Внешний вызов:
```
$('#columns').columns('setMaster', data);
```
Для вызова изнутри плагина используется this.setMaster(data).

### **setRange()**

Этот метод устанавливает диапазон строк на основе текущей страницы и итогового значения.

Внешний вызов:
```
$('#columns').columns('setRange');
```
Для вызова изнутри плагина используется this.setRange().

### **setTotal(int)**

Этот метод устанавливает итоговое количество строк для таблицы. По умолчанию итог вычисляется Columns. Для предотвращения Columns от перезаписи итога, поиск должен быть отключен.

Внешний вызов:
```
$('#columns').columns('setTotal', 100);
```
Для вызова изнутри плагина используется this.setTotal(100).

## Создание плагинов
Columns является расширяемым благодаря использованию плагинов и Columns API.

Основная структура плагина должна выглядеть так: Все плагины должны включать в себя метод `init` и` create`. Метод `init` вызывается только один раз во время инициализации. Метод `create` вызывается методом write перед каждым вызовом нового отображения таблицы.
```
if (typeof ColumnsPlugins === 'undefined') var ColumnsPlugins = {};
  ColumnsPlugins.your_plugin = {
      init: function() {

      },

      create: function() {

      }
  }
```
Плагины можно добавить в Columns, используя опцию plugins
```
var json = [{"col1":"row1", "col2":"row1", "col3":"row1"}, {"col1":"row2", "col2":"row2", "col3":"row2"}];

$('#columns').columns({ 
  data: json,
  plugins: ['gotopage']
});
```
### Обработчики событий

Это возможность настройки обработчиков событий для плагинов путем переписи следующих переменных.

`pageHandler`: Вызывается при использовании навигации по страницам (предыдущая или следующая страница). Запрашиваемая страница сохраняется в this.page перед вызовом pageHandler.

`searchHandler`: Вызывается при начале поиска. Поисковый запрос сохраняется в this.query перед вызовом searchHandler.

`sizeHandler`: Вызывается, когда размер таблицы изменен. Размер таблицы сохраняется в this.size перед вызовом sizeHandler.

`sortHandler`: Вызывается, когда таблица отсортирована. Поле sortBy сохраняется на this.sortBy, а направление сортировки сохраняется в this.reverse (если true, то по возрастанию) перед вызовом sortHandler.