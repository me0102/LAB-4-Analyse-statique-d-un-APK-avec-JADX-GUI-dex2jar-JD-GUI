# LAB-4-Analyse-statique-d-un-APK-avec-JADX-GUI-dex2jar-JD-GUI

Bonus : Réponses aux questions guidées
1. Quelles permissions demandées par l'application vous semblent excessives par rapport à sa fonction principale ?
Pour une application standard sans fonctionnalités avancées (comme une calculatrice ou une app de prise de notes locale), des permissions telles que READ_SMS, READ_CONTACTS, ACCESS_FINE_LOCATION ou RECORD_AUDIO sont considérées comme excessives et violent le principe de moindre privilège.

2. Identifiez un composant exporté et expliquez comment il pourrait être exploité par une application malveillante.
Si une activité gérant des actions sensibles (ex: TransfertFondsActivity) est exportée (android:exported="true"), une application malveillante installée sur le même appareil peut invoquer cette activité directement via un Intent explicite, contournant ainsi les écrans d'authentification préalables de l'application cible.

3. Si vous trouvez une URL en clair dans le code, comment recommanderiez-vous de la sécuriser ?
Il est recommandé de ne pas stocker d'URLs sensibles (endpoints d'API privés) en clair dans les fichiers .java ou strings.xml. On peut les obfusquer, les chiffrer à l'exécution, ou les placer dans des bibliothèques natives C/C++ (.so) via le JNI/NDK, ce qui rend l'analyse statique considérablement plus complexe.

4. Comment l'obfuscation du code complique-t-elle l'analyse statique ? Quelles parties restent généralement non obfusquées ?
L'obfuscation (via ProGuard/R8) supprime le code inutilisé, aplatit la structure des packages et renomme les classes, méthodes et variables avec des caractères dénués de sens (ex: a.b.c()). Cela détruit le contexte sémantique pour l'analyste. Cependant, les méthodes natives (JNI), les composants déclarés dans le manifeste (noms des Activités), ainsi que les ressources XML et chaînes de caractères restent généralement lisibles.

5. Comparez les risques entre une application qui stocke un token dans les SharedPreferences et une qui le stocke dans une variable en mémoire.
Les SharedPreferences stockent les données en clair dans un fichier XML sur le stockage de l'appareil. Elles sont vulnérables si l'appareil est rooté ou si allowBackup est activé. Une variable en mémoire est volatile et disparaît à la fermeture de l'app, ce qui est plus sûr pour le stockage à froid, mais reste vulnérable à l'exécution face à des attaques de memory dumping dynamiques (ex: via Frida).

6. Si vous trouvez android:allowBackup="true" dans le manifeste, quel est le risque associé et comment le corriger ?
Le risque est l'exfiltration de données locales privées via l'outil en ligne de commande ADB (adb backup). La correction consiste simplement à modifier la valeur en android:allowBackup="false" dans l'onglet <application> de l'AndroidManifest.xml.

7. Quelle est la différence de risque entre un composant avec exported="true" explicite et un avec un intent-filter sans attribut exported ?
Historiquement, si un composant possédait un intent-filter, Android le considérait implicitement comme exporté. Cela a causé de nombreuses failles accidentelles où des développeurs exposaient des composants sans le vouloir. Depuis Android 12 (API 31), cette permissivité implicite est interdite : tout composant avec un intent-filter doit déclarer explicitement android:exported="true" ou "false", réduisant ainsi la surface d'attaque accidentelle.

8. Comment évalueriez-vous la sécurité d'une application qui utilise WebView.setJavaScriptEnabled(true) ?
C'est un risque de sécurité majeur si la WebView charge du contenu non contrôlé. Cela expose l'application à des attaques de type XSS (Cross-Site Scripting). Si l'application utilise en plus addJavascriptInterface, un attaquant pourrait exécuter un script malveillant capable de faire le pont entre la page web et le code Java natif de l'application, compromettant potentiellement tout l'appareil.
