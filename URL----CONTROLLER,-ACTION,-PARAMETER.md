<pre>
# URI mit explode zerlegen
$tokens = explode('/', rtrim($_SERVER['REQUEST_URI']));
//print_r($tokens);

if (isset($tokens[1]) && !empty($tokens[1])) {
    $controllerName = ucfirst($tokens[1])  . 'Controller';

    // check if controller file exists
    if (file_exists("../Controllers/" . $controllerName . ".php")) {
        $classNamespace = "Controllers\\$controllerName";

        // instantiate requested controller class and pass the blog model
        $blog = new $classNamespace($blogModel);

        $param = null;
        if (isset($tokens[3]) && is_numeric($tokens[3])) {
            $param = $tokens[3];
        }

        // looking for action and call with additional param if given
        if (isset($tokens[2]) && !empty($tokens[2])) {
            $actionName = ucfirst($tokens[2])  . 'Action';
            $blog->{$actionName}($param);
        } else {
            $blog->indexAction();
        }

    } else {
        //no matching controller
        $error = new Controllers\ErrorController();
        $error->indexAction();
    }
} else {
    // default controller and action
    $blog = new \Controllers\BlogController($blogModel);
    $blog->indexAction();
    exit();
}

</pre>