
### STEP 1 :  Creating a list item in admin panel as “categoryseo” named in admin panel

  Code:-
  ```
<li class="{{ Request::is('admin/categoryseo/view') ?'active':'' }}"><a href="{{route('admin.categoryseo.view')}}">{{translate('categoryseo')}}</a></li>
```

The above code is written in  “third-party-inline-menu.blade.php”  file ,in which we have defined the  view file linked with the list items = “categoryseo”

### STEP 2:  Create a table in database named as “categoryseo”  along with its model by the help commad  “php artisan make:model categoryseo --migration”.

•	Define the schema of the categoryseo table in the migration file as 
```
 public function up()
    {
        Schema::create('categoryseos', function (Blueprint $table) {
            // $table->id();
            $table->string('Category')->primary();
            $table->string('Content');
            $table->boolean('Toggle');
            $table->text('Action');
            $table->timestamps();
        });
    }
```

•	Run the command “php artisan migrate” in terminal to reflect save the changes generated in migration file into the table.

### STEP 3 :  Create the function for view,update and delete for seeing , updating , and deleting the data from databse.

**1.	View Function**

	```
	public function view_categoryseo()
	{
	$Data =categoryseo::all()->sortByDesc('created_at');
	// dd($offersData);
	return view('admin-views.business-settings.categoryseo.view', compact('Data'));
	}


	```

**2  Update Function**

   ```
      public function update_categoryseo(Request $request)
    {
        $offer = new categoryseo();
        $offer->Category = $request->Category;// Assuming 'offer_id' is the field name from the form
        $offer->Category = $request->Category;

        $request->validate([
            'Category'=>['required', 'max:200', 'unique:categoryseos,Category']
        ],[
            'name.unique' => 'Category Already exists!'
        ]);
         $validatedData= $request->validate([
            'category' => 'required', // Ensure category is required and unique
        ], [
            // 'category.required' => 'Category field is required',
            'category.required' => 'Category field already exists',
        ]);
        category::create($validatedData);
        
         $offer->Content = $request['blog']; // Assuming the status is always enabled (1)
        $offer->save(); // Save the offer to the database
        Toastr::success(translate('Content_Added_successfully'));
        return redirect()->back();
    }

  ```

**3 Delete Function**
```
public function categoryseodelete($id , Request $request){
    $categoryseoid =  DB::table('Categoryseos')->where('id', $id)->first();
if(!$categoryseoid){
      $request->session()->flash('error','record not found');
        return redirect()->back();
   }

 
   $request->session()->flash('success','record found');

    DB::table('Categoryseos')->where('id', $id)->delete();

      Toastr::success(translate('category has been successfully deleted'));
      return redirect()->back();
  }

}

```

### STEP 4: Define the route of  view , update and delete function  in the file “admin.php”

 ``` 
    Route::group(['prefix' => 'categoryseo', 'as' => 'categoryseo.', 'middleware' => ['module:system_settings']], function () {
            Route::get('view', "BusinessSettingsController@view_categoryseo")->name('view');
            Route::post('Addoffer', 'BusinessSettingsController@update_categoryseo')->name('Add');
           Route::get('update/{Category}','BusinessSettingsController@updateStatus')->name('updateOffer');
           Route::get('delete/{Category}','BusinessSettingsController@deleteOffer')->name('deleteOffer');
           Route::post('/submit-form','BusinessSettingsController@store')->name('submit.form');    });
           
  ```



 

### STEP 5 : Create the view file in “Views>admin-views>business-setting>categoryseo>view.blade.php”

•	Integrated the design of required view template which is a drop-down menu to select category and a textarea is provided to write blog article 
•	In the below section of view file a table is maintained which is listing the blog along with its category and delete button  in the admin panel.
   
  ![image](https://github.com/aditikumari416/ecommerce/assets/122803244/b5fe2486-d02d-4fd4-be6e-1eaf0ba2dd6b)
  </br>
   </br>
    </br>

  ![image](https://github.com/aditikumari416/ecommerce/assets/122803244/a64dd3b9-23d3-4e6c-9efd-ede6f3505022)







