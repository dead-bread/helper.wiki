<pre>
# error_reporting on
error_reporting(E_ALL);
ini_set("display_errors", 1);

error_reporting(0); // Error Reporting komplett abschalten
error_reporting(E_ERROR | E_WARNING | E_PARSE); // Nur einfache Fehler melden
error_reporting(E_ERROR | E_WARNING | E_PARSE | E_NOTICE); // E_NOTICE bspw. bei Probleme mit Variablen
error_reporting(E_ALL & ~E_NOTICE); // Melde alle Fehler außer E_NOTICE
error_reporting(E_ALL); // Melde alle PHP Fehler (siehe Changelog)
error_reporting(-1); // Melde alle PHP Fehler
ini_set('error_reporting', E_ALL); // Dies entspricht error_reporting(E_ALL);
</pre>