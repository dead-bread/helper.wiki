<pre>
spl_autoload_register(function ($class) {
    require "../" . str_replace('\\', '/', $class) . '.php';
});
</pre>