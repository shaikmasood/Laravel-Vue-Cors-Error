# Laravel-Vue-Cors-Error
Access to XMLHttpRequest at 'https://api-endpoint.com' from origin 'https://frontend-ui.com' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.


Step1 - Create middleware

		    php artisan make:middleware CorsMiddleware

Step2 - Set header in Handle function 

		    $response = $next($request);

        	$response->headers->set('Access-Control-Allow-Origin', '*');
        	$response->headers->set('Access-Control-Allow-Methods', 'GET, POST');
        	$response->headers->set('Access-Control-Allow-Credentials', false); // set true if using authorization
        	$response->headers->set('Access-Control-Allow-Headers', 'X-Requested-With');
        	$response->headers->set('Content-Type', 'application/json');

        	return $response;
		
Step3 - If using Larvel 12 - Register middleware globally in **bootstrap/app.php**
		
    		a. Include in app.php before class declaration
    			  use App\Http\Middleware\CorsMiddleware; 
    		
    		b. Append $middleware->append(CorsMiddleware::class); middleware in **withMiddleware** function.. 
    		
      			->withMiddleware(function (Middleware $middleware): void {
      				$middleware->append(CorsMiddleware::class);
      			})
    			
    		c. You can also register middleware at route level by appending after route name in api.php 
    		
    			  Route::post('route-uri', 'AbcController@storeFunction')->name('route-name')->middleware(CorsMiddleware::class);

Step4 - From fronend you can pass header if you are uploading file or header is not required 
		
		    a. If uploading file
      		  headers: {
                  'Content-Type': 'multipart/form-data'
            }
		
		
Note - I hope this approach should work, if not please try making changes at server level in apache httpd.conf file
