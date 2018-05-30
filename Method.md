## Method List

* [query(string)](#query)
* [keys(array())](#keys)
* [hiddens(array())](#hiddens)
* [columns(array())](#columns)
* [orderBy(int)](#orderby)
* [sortBy(string)](#sortby)
* [width(array())](#width)
* [showSearch(boolean)](#showsearch)
* [showChk(boolean)](#showchk)
* [single(boolean)](#single)
* [search(array())](#search)
* [menu(array())](#menu)
* [action(string)](#action)
* [postMethod(boolean)](#postmethod)
* [tbTarget(string)](#tbtarget)
* [expandRow(boolean)](#expandrow)
* [title(string)](#title)
* [generate(string, Request)](#generate)

### query
***

| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| string  | Define your query used on paginate |``` $sqlFoo = "select a.id, a.email, a.name, a.address from foo a" ``` |


### keys
***

| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| array  | This parameter describes the key value that will be used in the checkbox or attribute id table row (tr) |``` SmartDevTable::keys(['id']) ``` |
| | Other than this parameter can be contain more than one values | ``` SmartDevTable::keys(['id','email']) ``` |


### hiddens
***

| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| array  | This parameter describes the hidden value that will not be show on paginate  |``` SmartDevTable::keys(['id']) ``` |
| | Other than this parameter can be contain more than one values | ``` SmartDevTable::keys(['id','email']) ``` |

### columns
***

| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| array  | This parameter describes column will be used on paginate. This column must be match with the query column statement (if using alias column, simply its select statement without having to include its alias) in the query string define above   |``` SmartDevTable::columns(['a.id', 'a.email', 'a.name', 'a.address']); ``` |

### orderby
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| integer  | This parameter describe ordering query by column with index column start from 1  |``` SmartDevTable::orderBy(1) ``` |


### sortby
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| string  | This parameter describe sorting query pagination, in default sort we used ``` ascending (ASC) sort ```  |``` SmartDevTable::sortBy('ASC') ```|

### width
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| array  | This parameter describe to set width column paginate. Column header must be match with your column or aliases in query string above without hidden columns |``` SmartDevTable::width('email' => 100, 'name' => 150, 'address' => 250) ```|


### showsearch
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| boolean  | This parameter describe the paginate used search filter query or not, default we used TRUE  |``` SmartDevTable::showSearch(TRUE) ```|


### showchk
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| boolean  | This parameter describe the paginate used column input checkbox or not, default we used TRUE  |``` SmartDevTable::showChk(TRUE) ```|


### single
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| boolean  | This parameter describe searching style, single it's mean we used one key filter and one keyword. if set to FALSE we used it with multiple keywords can be see at [search(array())](#search) attributes values |``` SmartDevTable::single(TRUE) ```|


### search
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| array  | This parameter describe column will be used on paginate search filter |``` SmartDevTable::search([['a.name','Name'],['a.email','Email'],['a.address','Address']]) ```|

### menu
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| array  | This parameter describe menus will be used on paginate like ``` add new record, edit record, delete record or preview ``` |``` SmartDevTable::menu(MENU_NAME => [METHOD_TYPE, URL, ONE_OR_MANY, BOOTSTRAP_FONT_CLASS_NAME, BOOTSTRAP_COLOR_CLASS, IS_AJAX]) ```|

### SmartDevTable::menu 
In general, this smartdevtable menu has several methods : 
- GET
  ex. ``` SmartDevTable::menu(['Add New Record' => ['GET', url('contact/new'), '1', 'mdi-action-open-in-new', 'blue darken-1']]); ```
- POST
  ex. ``` SmartDevTable::menu(['Delete Record' => ['POST', url('contact/delete), 'N', 'mdi-action-trash', 'red darken-1', 'isngajax']]); ```

### action
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| string  | This parameter describe uri segment used to action post of paginate |``` SmartDevTable::action(url('contact/list')) ```|

### postmethod
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| boolean  | This parameter describe paginate used ajax for request or just a redirect page if we set FALSE |``` SmartDevTable::postMethod(TRUE) ```|


### tbtarget
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| string  | This parameter describe div attribute used for ajax html response |``` SmartDevTable::tbTarget('lstContact') ```|

### expandrow
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| boolean  | This parameter describe the paginate use detail append into new table row. If set TRUE, first we must define url for the row detail request ``` SmartDevTable::detail('contact/detail'); ``` |``` SmartDevTable::expandRow(FALSE) ```|


### title
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| string  | This parameter describe title for paginate |``` SmartDevTable::title('List Conctact') ```|


### generate
***
| Param  | Description | Example |
| ------------- | ------------- | ------------- |
| string, Illuminate\Http\Request  | This parameter describe generate paginate with string of statement query above with Illuminate\Http\Request | on first loaded request ``` $smartTable = SmartDevTable::generate($sqlFoo, $request) ```|

if we had use [postMethod(TRUE)](#postmethod) :
```

$smartTable = SmartDevTable::generate($sqlRegencies, $request); |
if($request->input('data-post'))
{
   return $smartTable;
}
else
{
   $data = [
     'smartTable' => $smartTable
   ]; 
   return view(YOUR_VIEW_BLADE, $data);
} 

```
