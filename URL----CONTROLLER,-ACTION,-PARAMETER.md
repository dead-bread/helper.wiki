<pre>
# URI mit explode zerlegen
$tokens = explode('/', rtrim($_SERVER['REQUEST_URI']));

if (isset($tokens[1]) && !empty($tokens[1])) {
    $controllerName = ucfirst($tokens[1])  . 'Controller';

    // Prüfen, ob eine passende Datei für den angeforderten Controller existiert
    if (file_exists("../Controllers/" . $controllerName . ".php")) {
        $classNamespace = "Controllers\\$controllerName";

        // Passendes File zum angeforderten Controller gefunden, also instanzieren
        $controllerObj = new $classNamespace();

        // Gibt es ein token[3], und ist es id-fähig, dann kann der Parameter an 
        // die Controller-Klasse übergeben werden.
        $param = null;
        if (isset($tokens[3]) && is_numeric($tokens[3])) {
            $param = $tokens[3];
        }

        // Gibt es die angeforderte Action, dann aufrufen und $param übergeben
        if (isset($tokens[2]) && !empty($tokens[2])) {
            $actionName = ucfirst($tokens[2])  . 'Action';
            $controllerObj->{$actionName}($param);
        } else {
            $controllerObj->indexAction();
        }

    } else {
        // Wenn kein passender Controller gefunden wurde, dann den ErrorController aufrufen
        $error = new Controllers\ErrorController();
        $error->indexAction();
    }
} else {
    // Wenn es keinen token[1] gibt, dann haben wir root und laden den DefaultController
    $blog = new \Controllers\DefaultController();
    // ...und rufen die Default- also die indexAction auf
    $blog->indexAction();
    exit();
}

</pre>