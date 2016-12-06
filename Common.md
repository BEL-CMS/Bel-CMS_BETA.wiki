# Les fonctions Common::
* Common::Constant(); permet de crée une constant un par un ou par tableau
* Common::Debug(); permet de visualiser une variable(s) et de stopper le script si la variable exitAfter est sur true
* Common::IsEmpty(); permet de vérifier si la variable est vide
* Common::MakeConstant(); convertis la variable (texte) en Majuscule et d'enlever les caractères spéciaux et enlève les accent
* Common::Redirect(); fonction de redirection de page variable 1 = lien et variable 2 = le temps
* Common::ScanDirectory(); Scan les dossiers et renvoie en forme de tableau
* Common::ScanFiles(); Scan tout les fichiers dans le dossier passer en variable : accès complet, afficher l’extension, recherche uniquement les extension définit en variable
* Common::GetIp(); Récupère IP du visiteur ou met 127.0.0.1 si en local
* Common::TransformDate(); transforme la date d/m/Y H:i:s avec ou sans l'heure ou en custom
* Common::SendMail(); permet d'envoyer des e-mails
* Common::ConvertSize(); Convertis les unité de mesure.
* Common::ArrayChangeCaseUpper(); convertis les noms du tableau array() en majuscule
* Common::ArrayChangeCaseLower(); convertis les noms du tableau array() en minuscule
* Common::VarSecure(); Sécurise la variable (Enlève le php et garde le HTML) possibilité de pré-définir la sécurisation
* Common::TableExists(); Vérifie si la table demander existe
* Common::SecureRequest(); Sécurise la var ID
* Common::ExistsPage(); Vérifie si une page existe
* Common::ExistsSubPage(); Vérifie si une sous page existe exemple: blog/readmore
* Common::translate(); Vérifier si la constant existe avec 1er lettre en majuscule ou non
* Common::transformOpt(); Transforme les données var1|var2|var3 en tableau avec fonction boolen
* Common::Pagination(); Compte le nombre de ligne dans la BDD
* Common::PaginationHtml(); Retourne la pagination sous format HTML (ul li)
* Common::contryList(); Liste des pays
* debug(); Raccourci de Common::Debug();
* cesure_href(); Retire le lien du texte et met [LINK] à la place 