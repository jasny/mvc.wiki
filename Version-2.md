```php
<?php

use Jasny\App;
use Jasny\Router\CallbackRoutes;
use Jasny\Http\ServerRequest;
use Jasny\App\View;

$app = new App();
$request = $app->request;

$app->useView(new View\Twig({'path' => 'templates'}));
$app->view->getEnvironment()->addGlobal('foo', 'bar');

$routing = new MicroRouting();

$routing->get('/users/:id', function($id) use ($app) {
    $user = $app->db->users->fetch($id);
    if (!$user) {
        return new Response(404, [], "Not Found");
    }

    $body = $app->view->render('user.html.twig', compact('message'));
    return new Response(200, [], $body);
}

$routing->post('/users/:id', function($id) use ($app, $request) {
    $user = $app->db->users->fetch($id);
    if (!$user) {
        return new Response(404, [], "Not Found");
    }

    $values = $request->getParsedBody();
    $user->set($values);

    $validation = $app->db->validate($user);
    if ($validation->failed()) {
        return new Resposne(400, [], $valiation->getErrors());
    }

    $app->db->users->save($user);
    return new Response(303, ['Location' => "/users/{$id}"]);
}

$routing->on(404, function($response) {
    $message = $response->getBody();

    $body = $app->view->render('not-found.html.twig', compact('message'));
    return new Response(200, [], $body);
});

$app->router->setRoutes($routing);

$app->run();
```

## API

```php
$db = DB::getMappers();

$request = new ServerRequest();
$router = new Router($request, new MicroRoutes());

$router->getRoutes()->get('/users/:id', function ($id) use ($db) {
    $user = $db->users->fetch($id);
    
    if (!$user) {
        return Response::notFound("User not found");
    }
    
    return Response::success($user, 'application/json');
});

$router->getRoutes()->post('/users/', function () use ($db, $request) {
    $user = $db->users->create();
    
    $values = $request->getParsedBody();
    $user->setValues($values);
    
    $validation = $user->validate();
    if ($validation->hasFailed()) {
        return Response::badRequest($validation);
    }
    
    return Response::created("/users/{$user->id}", $user, 'application/json');
});


$router->getRoutes()->post('/user/:id', function ($id) use ($db, $request) {
    $user = $db->users->fetch($id);
    
    if (!$user) {
        return Response::notFound("User not found");
    }
    
    $values = $request->getParsedBody();
    $user->setValues($values);
    
    $validation = $user->validate();
    if ($validation->hasFailed()) {
        return Response::badRequest($validation->getErrors(), 'application/json');
    }
    
    return Response::success($user, 'application/json');
});
```