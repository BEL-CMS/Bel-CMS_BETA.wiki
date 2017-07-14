1er étape:
* Crée un dossier avec le nom de la page que vous désirez (exemple: ****************************************************NomDeLaPage**************************************************** )
* 3 fichiers minimum doit-être crée : models.php - controller.php - NomDeLaPage.php
* fichier supplémentaire: /pages/NomDeLaPage/css/styles.css (auto charger)
* fichier supplémentaire: /pages/NomDeLaPage/js/javascripts.js (auto charger)
* fichier supplémentaire: /pages/NomDeLaPage/lang/lang.fr.php (Common::constant(array('TESTING'=> 'tester')); 

****************************************************controller.php****************************************************
``````````````````````````
<?php
/**
 * Bel-CMS [Content management system]
 * @version 0.0.1
 * @link http://www.bel-cms.be
 * @link http://www.stive.eu
 * @license http://opensource.org/licenses/GPL-3.0 copyleft
 * @copyright 2014-2016 Bel-CMS
 * @author Stive - mail@stive.eu
 */

if (!defined('CHECK_INDEX')) {
   header($_SERVER['SERVER_PROTOCOL'] . ' 403 Direct access forbidden');
   exit(ERROR_INDEX);
}

class NomDeLaPage extends Pages
{
   var $models = array('ModelsNomDeLaPage');
   private $_error = false;

   function __construct()
   {
      parent::__construct();

      if ($_SESSION['pages']->NomDeLaPage->active == 0) { # Vérifie que la page est activer
         $this->error(INFO, 'La page team est désactiver', 'info'); # Message erreur et le type: info, error, success
	 $this->_error = true; # Erreur est déclarer sur true
      }
   }

   public function index () # nom de la page index
   {
      if ($this->_error === false) {
         $donnee['data'] = $this->ModelsNomDeLaPage->RecupereLesInformation(); # Récupère les données depuis BDD
         $var['var']     = array($var => 'data'); # Données récupère depuis la BDD ou mise 
	 $this->set($donnee); # Insérer les données (plusieurs set peuvent être mis)
	 $this->set($var); # Insérer les données (plusieurs set peuvent être mis)
	 $this->render('NomDeLaPagePhP'); # Le nom de la page PHP à afficher (exemple: index.php) 
      }
   }

   public function autrePage ($var1, var2, var3) # une autre page (exemple: http://bel-cms.be/NomDeLaPage/autrepage/var1/var2/var3)
   {
      if ($this->_error === false) {
         $d = array();
         $d ['data'] = $this->ModelsNomDeLaPage->GetData($var1, var2, var3);
         $this->set($d);
         $this->render('page2'); # page2.php sera appelé 
      }
   }
}
``````````````````````````
****************************************************models.php****************************************************
``````````````````````````
<?php
/**
 * Bel-CMS [Content management system]
 * @version 0.0.1
 * @link http://www.bel-cms.be
 * @link http://www.stive.eu
 * @license http://opensource.org/licenses/GPL-3.0 copyleft
 * @copyright 2014-2016 Bel-CMS
 * @author Stive - mail@stive.eu
 */

if (!defined('CHECK_INDEX')) {
	header($_SERVER['SERVER_PROTOCOL'] . ' 403 Direct access forbidden');
	exit(ERROR_INDEX);
}

class ModelsNomDeLaPage
{
   public function get (var1, var2, var3)
   {
      $where[] = array(
            'name'  => 'activate',
            'value' => $var1
      );

      $sql = New BDD();
      $sql->table('TABLE');
      $this->sql->where($where);
      $this->sql->orderby(array(array('name' => 'orderby', 'type' => 'ASC')));
      $this->sql->queryOne();

      $return = $this->sql->data;
      return $return;
   }
}
``````````````````````````