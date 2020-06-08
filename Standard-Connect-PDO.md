<pre>
$dsn = "mysql:host=localhost;dbname=dbname;charset=utf8mb4";
$options = [
    PDO::ATTR_EMULATE_PREPARES   => false,
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
];
try {
    $pdo = new \PDO($dsn, "user", "password", $options);
} catch (PDOException $e) {
    echo 'Connection failed: ' . $e->getMessage();
}
</pre>

Für SQLite (übergeordneter Ordner muss schreibbar für den Webserver sein)


<pre>
$pdo = new PDO('sqlite:/home/harry/sqlities/somedb.db');
</pre>