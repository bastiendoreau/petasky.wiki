## Conception des jars
Les programmes ont été créés avec Eclipse, compilés et packagés avec Maven.<br/>
Ils ont tous été créés dans le même projet et dans le même package '_sparkjava_'. <br/>
Chaque programme a une fonction '_main_' d'où l'importance de spécifier la classe avec le chemin d’accès :<br/>
 sparkjava.SparkGreaterThan ou sparkjava.SparkManyFiles ... <br/>
Les commandes Maven utilisées sont<br/>
mvn compile<br/>
mvn package<br/>
Un jar est alors généré dans le répertoire target du projet avec pour nom sparkjava-0.0.0-1-SNAPSHOT<br/>
<br/>

## Présentation des programmes, de leurs utilisations et de leurs limites.
### SparkGreaterThan <br/>
Ce JAR récupère un fichier csv et opére plusieurs traitements.<br/>
Récupération de certaines valeurs sur chaque ligne (tuple) et enregistrement en mémoire dans des JavaRDD<Long>. <br/>
Filtrage de ces valeurs sur des critères précis ( > , > & < , == ) en enregistrement en mémoire ds de nouveaux JavaRDD.<br/>
Décompte des résultats obtenus. <br/>
Enregistrement d'un JavaRDD en base. <br/>
<br/>
Ce JAR est appliqué sur obj.csv (voir conteneur Swift sur Openstack), une base de type 'lsst' de 4 millions de tuples. <br/>
Pour récupérer un champ précis d'une ligne (du JavaRDD), on utilisera la fonction '_split_' qui découpe la ligne à chaque virgule et rentre tous les morceaux de la ligne dans un tableau. <br/>
Il suffit alors de récupérer la bonne valeur du tableau.<br/>
Des marqueurs de temps permettent de quantifier le temps pris pour ces opérations. Comme attendu, les opérations de mapping sont négligeables (qq millisecondes) <br/>
Les traitements sont effectués lors des 'count' et ces derniers sont de l'ordre de 30 sec sur Openstack. <br/>
L'enregistrement final du JavaRDD en base dure environ 80 secondes.<br/>
Résultats attendus - <br/>
Valeur 1 Objectid  > 433327840000000 : 801171<br/>
Valeur 3 ra_ps > 90° : 752629<br/>
Valeur 55 ue1_sg > 0.17 & < 0.18 : 17360<br/>
<br/>

### SparkJoinLsst<br/>
Cet éxécutable permet d'effectuer une jointure entre la table Object et la table ForcedSource dans la base lsst<br/>
Le champ "deepSourceId" et le champ "psfFlux" de la table ForcedSource sont récupérés ainsi que les champs "deepSourceId", "ra" et "decl" de la table Object.<br/>
Une jointure est réalisée sur le champ commun "deepSourceId".<br/>
Le résultat de la jointure étant du type JavaPairRDD<String, Tuple2<String, String>>, càd peu pratique à utiliser, toutes les valeurs sont concaténées dans un String.<br/>
Le résultat est donc un JavaRDD<String>
Ce résultat est enregistré dans le répertoire indiqué par le troisième argument<br/>
<br/>
Au total trois arguments doivent être donnés : les deux tables en question ainsi qu'un répertoire où sera écrit le résultat.<br/> 
Exemple : arg1: ForcedSource_100.32.csv    arg2: Object_10032.csv     arg3: sortieJoinlsst  <br/>
Résultats attendus : <br/>
Différents temps d'éxécution, <br/>
Concaténation de deepSourceId, psfFlux, ra et decl. Les trois premières lignes sont récupérées et affichées. <br/>
4401452420171823;116.34999847;7.41394368998967;36.7138330256472, <br/>
4401452420171823;39.173599243;7.41394368998967;36.7138330256472, <br/>
4401452420171823;89.143501282;7.41394368998967;36.7138330256472 <br/>


### SparkManyFiles<br/>
Ce JAR permet de récuperer tous les fichiers (tableaux en csv) d'un répertoire défini en argument et de les enregistrer dans un JavaPairRDD <br/>
La deuxième valeur de chaque ligne du fichier est filtrée et ajoutée à un résultat. <br/>
Ce résultat est enregistré dans un fichier de destination défini en argument <br/>
<br/>
Ce JAR fonctionne en production avec Openstack en utilisant un répertoire de fichiers 'repcsv'. Il ne fonctionne pas avec le répertoire 'lsst' de 1.9 Tera en raison de problèmes de mémoire. <br/>
En effet, la fonction '_wholeTextFiles_' utilisée sur le SparkContext ne fonctionne qu'avec de petits fichiers.<br/>
 


