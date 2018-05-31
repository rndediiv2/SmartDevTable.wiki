```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use rndediiv2\SmartDevTable\Facades\SmartDevTable;

class ContactController extends Controller
{
    public function listContact(Request $request)
    {
        $sqlContact = "SELECT a.id, a.name as 'Full Name', a.address AS 'Address', a.contact_number AS 'Phone Number', a.email as 'Email Contact'
                       FROM contacts a";
        SmartDevTable::keys(['id']);
        SmartDevTable::hiddens(['id']);
        SmartDevTable::columns([
            'a.id', 'a.name', 'a.address', 'a.contact_number', 'a.email'
        ]);
        SmartDevTable::orderBy(1);
        SmartDevTable::sortBy("ASC");
        SmartDevTable::width([
            'Full Name' => 300,
            'Address' => 350,
            'Phone Number' => 100,
            'Email Contact' => 100
        ]);
        SmartDevTable::showSearch(TRUE);
        SmartDevTable::showChk(TRUE);
        SmartDevTable::single(FALSE);
        SmartDevTable::search([
            ['a.name', 'Full Name'],
            ['a.address', 'Address'],
            ['a.contact_number', 'Phone Number'],
            ['a.email', 'Email Contact']
        ]);
        SmartDevTable::menu([
            'Preview' => [
                'GET', url('contact/detail'), '1', 'mdi-action-open-in-new'
            ]
        ]);
        SmartDevTable::action(url('contact'));
        SmartDevTable::postMethod(TRUE);
        SmartDevTable::tbTarget('listContact');
        SmartDevTable::expandRow(TRUE);
        SmartDevTable::title("Phone Book");

        $smartTable = SmartDevTable::generate($sqlContact, $request);

        if($request->input('data-post'))
        {
            return $smartTable;
        }
        else
        {
            $data = [
                'smartTable' => $smartTable
            ];
            return view('components.table.paging', $data);
        }
    }
    
}
```