<pre>
namespace Models;

/**
 * View Model
 */
class ViewModel
{
    // Pfad zum Template
    private $path = '..' . DIRECTORY_SEPARATOR . 'Views';
    // Name des Templates, default ist Index
    private $template = 'Index';

    /**
     * Alle zum Template gehörigen Variablen werden hier gespeichert
     */
    private $_ = [];

    /**
     * An View übergebene Key/Value-Paare als Variablen zur Verfügung stellen
     *
     * @param String $key
     * @param String $value
     */
    public function assign($key, $value){
        $this->_[$key] = $value;
    }


    /**
     * Templatenamen setzen
     *
     * @param String $template name des Templates
     */
    public function setTemplate($template = 'Index'){
        $this->template = $template;
    }

    /**
     * Ein Template-File laden und zurückgeben
     *
     * @param string $tpl Name des Template-Files (wenn nicht durch setTemplate() gesetzt).
     * @return string Output des Templates
     */
    public function loadTemplate($tpl = null){
        if (!isset($tpl)) {
            $tpl = $this->template;
        }
        // Prüfen, ob das Template-File existiert
        $file = $this->path . DIRECTORY_SEPARATOR . $tpl . '.php';
        $exists = file_exists($file);

        if ($exists){
            // Output buffern, bis das Template eingebunden ist.
            ob_start();

            include $file;
            $output = ob_get_contents();

            ob_end_clean();

            return $output;
        } else {
            // Fehlerwenn Template nicht existiert -> error message.
            return 'Template existiert nicht!;
        }
    }

    /**
     * Laden und rendern des Template-Files
     *
     * @param string $tpl Name eines direkt an die Render-Methode übergebenen Template-Files.
     * @return void
     */
    public function render($tpl = null) {
        if (isset($tpl)) {
            $output = $this->loadTemplate($tpl);
        } else {
            $output = $this->loadTemplate();
        }

        echo $output;
    }
}
</pre>