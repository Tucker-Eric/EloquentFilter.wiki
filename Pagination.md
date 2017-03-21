If you want to paginate your query and keep the url query string without having to use:

```php
{!! $pages->appends(Input::except('page'))->render() !!}
```

The `paginateFilter()` and `simplePaginateFilter()` methods accept the same input as [Laravel's paginator](https://laravel.com/docs/master/pagination#basic-usage) and returns the respective paginator.

```php
class UserController extends Controller
{
	public function index(Request $request)
    {
        $users = User::filter($request->all())->paginateFilter();

        return view('users.index', compact('users'));
    }
```

OR:

```php
    public function simpleIndex(Request $request)
    {
        $users = User::filter($request->all())->simplePaginateFilter();

        return view('users.index', compact('users'));
    }
}
```

In your view `$users->render()` will return pagination links as it normally would but with the original query string with empty input ignored.