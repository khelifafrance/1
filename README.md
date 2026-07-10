
<html lang="fr">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title> Droits et Devoirs - Quiz</title>

<style>

body{
    font-family: Arial, sans-serif;
    background:#704949;
    text-align:center;
}

h3{
    color:#0055a4;
    font-size:28px;
}

#quiz{
    background:rgb(65,96,104);
    width:80%;
    max-width:600px;
    margin:auto;
    padding:20px;
    border-radius:10px;
}

#question{
    font-size:20px;
    font-weight:bold;
    margin-bottom:20px;
}

#answers button,
#next{

    display:block;
    width:90%;
    margin:10px auto;
    padding:12px;
    border:none;
    border-radius:5px;
    cursor:pointer;
    font-size:16px;

}

#answers button{

background:#bea1a6;

}


#answers button:hover{

background:#b2cf6e;

}


#next{

background:#01075a;
color:white;

}


#progress-container{

width:80%;
max-width:600px;
height:30px;
background:#dda1a1;
margin:30px auto;
border-radius:20px;
overflow:hidden;

}


#progress-bar{

height:100%;
width:0%;
background:linear-gradient(90deg,red,orange,green);
color:white;
font-weight:bold;
line-height:30px;
transition:0.5s;

}


</style>

</head>


<body>


<h1>Examin Civique 2026 </h1>



<div id="quiz">


<div id="question"></div>


<div id="answers"></div>


<button id="next" disabled>
Question suivante
</button>


</div>



<div id="progress-container">

<div id="progress-bar">

0%

</div>

</div>



<script>


const questions = [

  {
question:"Qui nomme le Premier ministre ?",
answers:["Le Président de la République","Le Sénat","Le maire"],
correct:0
},

{
question:"Le Parlement est composé :",
answers:["De l'Assemblée nationale et du Sénat","Du Président et du Sénat","Des maires et des préfets"],
correct:0
},

{
question:"Qu'est-ce que le pouvoir exécutif ?",
answers:["Le pouvoir d'appliquer les lois","Le pouvoir de juger","Le pouvoir de voter les lois"],
correct:0
},

{
question:"Les dirigeants sont élus par les citoyens dans :",
answers:["Une démocratie","Une monarchie absolue","Une dictature"],
correct:0
},

{
question:"A-t-on le droit de ne pas respecter une loi ?",
answers:["Oui","Non","Seulement le dimanche"],
correct:1
},

{
question:"Qui doit respecter la loi ?",
answers:["Tous les citoyens","Seulement les adultes","Seulement les élus"],
correct:0
},

{
question:"Quel est le rôle de l'autorité judiciaire ?",
answers:["Rendre la justice","Faire les lois","Diriger le gouvernement"],
correct:0
},

{
question:"Quel pouvoir détient un juge ?",
answers:["Le pouvoir judiciaire","Le pouvoir exécutif","Le pouvoir législatif"],
correct:0
},

{
question:"L'autorité judiciaire est exercée par :",
answers:["Les juges","Les députés","Les ministres"],
correct:0
},

{
question:"Que se passe-t-il si un ministre ne respecte pas la loi ?",
answers:["Il peut être jugé","Rien","Il devient sénateur"],
correct:0
},

{
question:"Qui est élu lors des élections législatives ?",
answers:["Les députés","Les sénateurs","Les maires"],
correct:0
},

{
question:"Combien de députés composent l’Assemblée nationale ?",
answers:["577","348","101"],
correct:0
},

{
question:"Quand sont élus les sénateurs ?",
answers:["Tous les 3 ans pour la moitié d'entre eux","Tous les ans","Tous les 10 ans"],
correct:0
},

{
question:"Qui est élu lors des élections municipales ?",
answers:["Les conseillers municipaux","Les députés","Les sénateurs"],
correct:0
},

{
question:"Qui est élu lors des élections présidentielles ?",
answers:["Le Président de la République","Le Premier ministre","Le préfet"],
correct:0
},

{
question:"À partir de quel âge a-t-on le droit de voter ?",
answers:["18 ans","16 ans","21 ans"],
correct:0
},

{
question:"Pour combien de temps est élu le Président de la République ?",
answers:["5 ans","7 ans","4 ans"],
correct:0
},

{
question:"Pour combien de temps sont élus les députés ?",
answers:["5 ans","6 ans","7 ans"],
correct:0
},

{
question:"Pour combien de temps sont élus les sénateurs ?",
answers:["6 ans","5 ans","9 ans"],
correct:0
},

{
question:"Qui possède le pouvoir exécutif ?",
answers:["Le Président et le Gouvernement","Les juges","Le Parlement"],
correct:0
},

{
question:"Quelle condition est nécessaire pour voter aux élections ?",
answers:["Être inscrit sur les listes électorales","Avoir un passeport","Être marié"],
correct:0
},

{
question:"Qui peut voter aux élections en France ?",
answers:["Les citoyens français majeurs inscrits","Tous les habitants","Tous les touristes"],
correct:0
},

{
question:"Que signifie « suffrage universel » ?",
answers:["Tous les citoyens majeurs peuvent voter","Seuls les élus votent","Seuls les hommes votent"],
correct:0
},

{
question:"Concernant les partis politiques, quelle proposition est correcte ?",
answers:["Ils participent à la vie démocratique","Ils rendent la justice","Ils remplacent le Parlement"],
correct:0
},

{
question:"Quel est le rôle des députés ?",
answers:["Voter les lois","Juger les citoyens","Nommer les maires"],
correct:0
},

{
question:"Quels sont les trois pouvoirs ?",
answers:["Exécutif, législatif et judiciaire","Président, Sénat et mairie","Police, armée et justice"],
correct:0
},
{
question:"En quelle année a débuté la Révolution française ?",
answers:["1789","1815","1945"],
correct:0
},

{
question:"Qui était Napoléon Ier ?",
answers:["Le premier empereur des Français","Un roi d'Angleterre","Un président"],
correct:0
},

{
question:"Lequel de ces personnages historiques est français ?",
answers:["Charles de Gaulle","Abraham Lincoln","Nelson Mandela"],
correct:0
},

{
question:"Dans quelle République est-on aujourd'hui ?",
answers:["La Ve République","La IVe République","La IIIe République"],
correct:0
},

{
question:"Qu'est-ce que la Shoah ?",
answers:["Le génocide des Juifs pendant la Seconde Guerre mondiale","Une bataille","Une révolution"],
correct:0
},

{
question:"Quel pays a été colonisé par la France ?",
answers:["L'Algérie","Le Japon","Le Brésil"],
correct:0
},

{
question:"Qui a rendu l'école gratuite, laïque et obligatoire ?",
answers:["Jules Ferry","Napoléon Ier","Victor Hugo"],
correct:0
},

{
question:"Quand a eu lieu la Seconde Guerre mondiale ?",
answers:["1939-1945","1914-1918","1946-1950"],
correct:0
},

{
question:"Quand a eu lieu la Première Guerre mondiale ?",
answers:["1914-1918","1939-1945","1870-1871"],
correct:0
},

{
question:"En quelle année a été créée la Communauté économique européenne (CEE) ?",
answers:["1957","1945","1968"],
correct:0
},

{
question:"Le 11 novembre correspond à :",
answers:["L'Armistice de 1918","La Fête nationale","La Victoire de 1945"],
correct:0
},

{
question:"Qui a été le premier Président de la Ve République ?",
answers:["Charles de Gaulle","François Mitterrand","Georges Pompidou"],
correct:0
},

{
question:"En quelle année l'esclavage a-t-il été définitivement aboli en France ?",
answers:["1848","1789","1905"],
correct:0
},

{
question:"Depuis quelle année l'école publique est-elle gratuite ?",
answers:["1881","1958","1789"],
correct:0
},

{
question:"Combien y a-t-il eu de Républiques en France ?",
answers:["5","4","6"],
correct:0
},

{
question:"Qui était le roi de France pendant la Révolution française ?",
answers:["Louis XVI","Louis XIV","Henri IV"],
correct:0
},
{
question:"Comment s’appelle la Constitution actuelle de la France ?",
answers:["La Constitution de la Ve République","La Constitution de la IVe République","La Charte de l'environnement"],
correct:0
},

{
question:"Comment s'appelle le texte qui énonce les droits et devoirs des personnes résidant en France ?",
answers:["La Charte des droits et devoirs du citoyen français","Le Code civil","La Constitution européenne"],
correct:0
},

{
question:"Concernant les droits individuels, quelle proposition est correcte ?",
answers:["Ils sont garantis par la loi","Ils dépendent de la religion","Ils sont réservés aux hommes"],
correct:0
},

{
question:"De quelle année date la Déclaration des droits de l’homme et du citoyen ?",
answers:["1789","1905","1958"],
correct:0
},

{
question:"Lequel de ces droits est un droit fondamental ?",
answers:["La liberté d'expression","Le droit de conduire","Le droit aux vacances"],
correct:0
},

{
question:"Parmi ces textes, lequel garantit les droits et libertés en France ?",
answers:["La Déclaration des droits de l'homme et du citoyen","Le Code de la route","Le Code du travail"],
correct:0
},

{
question:"Qu’est-ce que la liberté d’expression ?",
answers:["Le droit d'exprimer ses opinions dans le respect de la loi","Le droit d'insulter les autres","Le droit de diffuser de fausses informations"],
correct:0
},

{
question:"Quel droit permet à une personne de se défendre devant la justice ?",
answers:["Le droit à la défense","Le droit de vote","Le droit de grève"],
correct:0
},

{
question:"Quel est le texte fondateur établissant en France les droits et les devoirs de chaque citoyen ?",
answers:["La Déclaration des droits de l'homme et du citoyen","Le Code pénal","La Marseillaise"],
correct:0
},

{
question:"Quel texte a été adopté pendant la Révolution française ?",
answers:["La Déclaration des droits de l'homme et du citoyen","La Constitution de 1958","Le Traité de Rome"],
correct:0
},

{
question:"Quelle liberté permet à une personne de ne pas avoir de religion ?",
answers:["La liberté de conscience","La liberté de circulation","La liberté de réunion"],
correct:0
},

{
question:"Une femme peut avorter :",
answers:["Selon les conditions prévues par la loi","Jamais","Seulement avec l'accord de son mari"],
correct:0
},

{
question:"Est-il toujours possible de divorcer ?",
answers:["Oui","Non","Seulement après 20 ans de mariage"],
correct:0
},

{
question:"La peine de mort est :",
answers:["Abolie","Toujours appliquée","Réservée aux crimes graves"],
correct:0
},

{
question:"Concernant les limites aux libertés individuelles, quelle proposition est correcte ?",
answers:["Les libertés s'exercent dans le respect de la loi","Les libertés sont illimitées","La loi ne fixe aucune limite"],
correct:0
},

{
question:"En France, est-ce légal d'être marié à plusieurs personnes en même temps ?",
answers:["Non","Oui","Seulement avec une autorisation"],
correct:0
},

{
question:"Faut-il réduire ses déchets ?",
answers:["Oui","Non","Seulement en été"],
correct:0
},

{
question:"Jeter une bouteille dans la rue est :",
answers:["Interdit","Autorisé","Obligatoire"],
correct:0
},

{
question:"Pourquoi les libertés individuelles peuvent-elles être limitées ?",
answers:["Pour protéger les droits des autres et l'ordre public","Pour supprimer les droits","Sans raison"],
correct:0
},

{
question:"Que doit faire une personne en cas d’accident ?",
answers:["Porter secours ou appeler les secours","Partir","Filmer la scène"],
correct:0
},

{
question:"Que permet la citoyenneté française ?",
answers:["Voter, être élu et participer à la vie démocratique","Ne plus payer d'impôts","Conduire sans permis"],
correct:0
},

{
question:"Que risque une personne qui ne respecte pas la loi ?",
answers:["Une sanction","Une récompense","Aucune conséquence"],
correct:0
},

{
question:"Quel est le rôle de la gendarmerie ?",
answers:["Assurer la sécurité et faire respecter la loi","Voter les lois","Rendre la justice"],
correct:0
},

{
question:"Quel est le rôle de la police ?",
answers:["Protéger les personnes et faire respecter la loi","Créer les lois","Diriger les communes"],
correct:0
},

{
question:"Qu'est-ce qu'une infraction ?",
answers:["Une violation de la loi","Une récompense","Un droit"],
correct:0
},

{
question:"Comment peut-on réduire ses déchets ?",
answers:["Recycler et trier","Les jeter dans la rue","Les brûler partout"],
correct:0
},

{
question:"Déposer une machine à laver cassée sur le trottoir est :",
answers:["Interdit","Autorisé","Obligatoire"],
correct:0
},

{
question:"En quoi consiste la traite des êtres humains ?",
answers:["L'exploitation illégale de personnes","Le commerce légal","Le tourisme"],
correct:0
},

{
question:"Que doit faire une victime de violences ?",
answers:["Prévenir la police, la gendarmerie ou appeler le 17","Ne rien dire","Quitter définitivement la France"],
correct:0
},
{
question:"Quel numéro d'urgence permet d'appeler les pompiers ?",
answers:["18","15","112"],
correct:0
},

{
question:"Après avoir obtenu le permis de conduire, que faut-il faire pour pouvoir conduire sa voiture ?",
answers:["Souscrire une assurance","Acheter une remorque","Obtenir une autorisation de la mairie"],
correct:0
},

{
question:"À quelles conditions un mariage est-il reconnu juridiquement ?",
answers:["S'il est célébré à la mairie","S'il est célébré à l'église","S'il est célébré en famille"],
correct:0
},

{
question:"Quand faut-il déclarer son enfant au service d'état civil de la mairie ?",
answers:["Dans les 5 jours suivant la naissance","Dans le mois","À un an"],
correct:0
},

{
question:"Le travail non déclaré est :",
answers:["Illégal","Autorisé","Facultatif"],
correct:0
},

{
question:"Que doit faire un employeur pour fixer un salaire ?",
answers:["Respecter le SMIC et la loi","Choisir n'importe quel montant","Demander l'autorisation du maire"],
correct:0
},

{
question:"Qu'est-ce que le SMIC ?",
answers:["Le salaire minimum légal","Une aide au logement","Une taxe"],
correct:0
},

{
question:"Quelle est la première démarche à réaliser pour chercher un emploi ?",
answers:["Préparer un CV","Acheter une voiture","Ouvrir un commerce"],
correct:0
},

{
question:"Quelle est la durée légale du temps de travail par semaine ?",
answers:["35 heures","40 heures","39 heures"],
correct:0
},

{
question:"Qui est aidé par France Travail ?",
answers:["Les demandeurs d'emploi","Les touristes","Les retraités uniquement"],
correct:0
},

{
question:"Une personne étrangère en situation régulière peut créer son entreprise :",
answers:["Oui, sous certaines conditions","Jamais","Seulement après 20 ans"],
correct:0
},

{
question:"Une femme peut-elle créer son entreprise ?",
answers:["Oui","Non","Seulement avec l'accord de son mari"],
correct:0
},

{
question:"À partir de quel âge un mineur peut-il travailler ?",
answers:["16 ans","14 ans","18 ans"],
correct:0
},

{
question:"Auprès de quel organisme faut-il demander le remboursement des frais de santé ?",
answers:["L'Assurance Maladie","La mairie","La préfecture"],
correct:0
},

{
question:"Qu’est-ce qu’un numéro d’urgence ?",
answers:["Un numéro à appeler en cas de danger","Le numéro de son médecin","Le numéro de son employeur"],
correct:0
},
{
question:"À quoi correspond la date du 14 juillet ?",
answers:["La prise de la Bastille","L'Armistice de 1918","La fin de la Seconde Guerre mondiale"],
correct:0
},

{
question:"Quel est l’un des symboles de la République française ?",
answers:["Marianne","La Tour Eiffel","Le Louvre"],
correct:0
},

{
question:"Le principe d’égalité signifie que :",
answers:["Tous sont égaux devant la loi","Tout le monde gagne le même salaire","Tout le monde a les mêmes opinions"],
correct:0
},

{
question:"« Liberté, Égalité, Fraternité », c’est :",
answers:["La devise de la République","L'hymne national","Le drapeau"],
correct:0
},

{
question:"A-t-on le droit d'insulter publiquement quelqu’un parce qu’il est différent ?",
answers:["Non","Oui","Seulement sur Internet"],
correct:0
},

{
question:"Certains métiers peuvent-ils être réservés aux hommes ?",
answers:["Non","Oui","Seulement dans le secteur privé"],
correct:0
},

{
question:"De quand date la Constitution de la Ve République ?",
answers:["1958","1946","1789"],
correct:0
},

{
question:"Le régime de la France est :",
answers:["Une République","Une monarchie","Un empire"],
correct:0
},

{
question:"Lequel de ces symboles représente officiellement la République française ?",
answers:["Marianne","Le coq","La baguette"],
correct:0
},

{
question:"Où peut-on voir la devise de la République ?",
answers:["Sur les mairies et les écoles","Uniquement à l'Élysée","Seulement au Sénat"],
correct:0
},

{
question:"Quels sont des symboles officiels de la République française ?",
answers:["Le drapeau, Marianne et la Marseillaise","La Tour Eiffel et le Louvre","Le TGV et Concorde"],
correct:0
},

{
question:"Qu’est-ce que l’égalité ?",
answers:["Les mêmes droits et devoirs pour tous","Avoir le même salaire","Avoir la même religion"],
correct:0
},

{
question:"Que signifie la liberté ?",
answers:["Pouvoir agir dans le respect de la loi","Faire tout ce que l'on veut","Ne respecter aucune règle"],
correct:0
},

{
question:"Que signifie le mot « fraternité » ?",
answers:["La solidarité entre les citoyens","La richesse","La compétition"],
correct:0
},

{
question:"Quel animal est un symbole de la France ?",
answers:["Le coq","Le lion","L'aigle"],
correct:0
},

{
question:"Quel est l’un des rôles des associations ?",
answers:["Aider les personnes et organiser des activités","Voter les lois","Rendre la justice"],
correct:0
},

{
question:"Quel est le nom de l'hymne national ?",
answers:["La Marseillaise","Le Chant du départ","L'Internationale"],
correct:0
},

{
question:"Quel symbole de la République française est tricolore ?",
answers:["Le drapeau","Marianne","Le Sénat"],
correct:0
},

{
question:"Quelle est la date de la fête nationale française ?",
answers:["14 juillet","11 novembre","8 mai"],
correct:0
},

{
question:"Quelle est la devise de la République française ?",
answers:["Liberté, Égalité, Fraternité","Travail, Famille, Patrie","Paix et Justice"],
correct:0
},

{
question:"Quelle est la langue officielle de la République française ?",
answers:["Le français","L'anglais","Le latin"],
correct:0
},

{
question:"Quelle est la place de la langue française dans la République ?",
answers:["C'est la langue officielle","C'est une langue régionale","Elle est facultative"],
correct:0
},

{
question:"Quelle liberté permet à chacun d’exprimer ses idées ?",
answers:["La liberté d'expression","La liberté de circulation","La liberté de commerce"],
correct:0
},

{
question:"La liberté d'expression :",
answers:["Est garantie dans le respect de la loi","Permet d'insulter librement","Est interdite"],
correct:0
},

{
question:"Quelles sont les couleurs du drapeau français ?",
answers:["Bleu, blanc, rouge","Rouge, jaune, vert","Bleu, noir, blanc"],
correct:0
},

{
question:"Qu'est-ce que la Marseillaise ?",
answers:["L'hymne national","Le drapeau","La devise"],
correct:0
},

{
question:"Que se déroule traditionnellement sur les Champs-Élysées le 14 juillet ?",
answers:["Le défilé militaire","Le Tour de France","Un marathon"],
correct:0
},

{
question:"Qui est Marianne ?",
answers:["Le symbole de la République","Une reine","Une chanteuse"],
correct:0
},

{
question:"Une personne peut-elle changer librement de religion ?",
answers:["Oui","Non","Seulement avec une autorisation"],
correct:0
},

{
question:"« La France est une République indivisible, ..., démocratique et sociale »",
answers:["Laïque","Catholique","Monarchique"],
correct:0
},

{
question:"En quelle année la loi de séparation des Églises et de l'État a-t-elle été votée ?",
answers:["1905","1789","1946"],
correct:0
},

{
question:"Que permet le principe de laïcité ?",
answers:["La liberté de conscience","D'imposer une religion","D'interdire les religions"],
correct:0
},

{
question:"Quel droit est garanti par la laïcité ?",
answers:["La liberté de religion et de conscience","Le droit de conduire","Le droit de vote à 16 ans"],
correct:0
},

{
question:"Pourquoi la laïcité doit-elle être respectée à l'école ?",
answers:["Pour respecter les convictions de chacun","Pour imposer une religion","Pour interdire les élèves étrangers"],
correct:0
},

{
question:"Qu'est-ce que la laïcité ?",
answers:["La neutralité de l'État envers les religions","Une religion","Un parti politique"],
correct:0
},

{
question:"Un enfant peut-il refuser d’aller à l’école pour une raison religieuse ?",
answers:["Non","Oui","Seulement avec l'accord de ses parents"],
correct:0
},

{
question:"Une personne a-t-elle le droit de ne pas croire en une religion ?",
answers:["Oui","Non","Seulement à partir de 18 ans"],
correct:0
},

{
question:"Concernant l'accès aux soins, quelle proposition est correcte ?",
answers:["Toute personne a accès aux soins","Seuls les salariés peuvent être soignés","Les soins sont réservés aux Français"],
correct:0
},

{
question:"En cas de problème de santé non urgent, à qui faut-il s’adresser en premier ?",
answers:["À son médecin traitant","Aux pompiers","À la police"],
correct:0
},

{
question:"Quel est le rôle du médecin traitant ?",
answers:["Assurer le suivi médical du patient","Délivrer un permis","Juger les patients"],
correct:0
},

{
question:"Dans quelles situations doit-on se rendre aux urgences de l'hôpital ?",
answers:["En cas d'urgence médicale","Pour un simple rhume","Pour demander une ordonnance"],
correct:0
},

{
question:"Quel est l’objectif des vaccinations obligatoires ?",
answers:["Protéger contre certaines maladies","Remplacer les médicaments","Éviter les consultations"],
correct:0
},

{
question:"À quoi sert la carte Vitale ?",
answers:["À faciliter le remboursement des soins","À payer les impôts","À voter"],
correct:0
},

{
question:"À quoi sert une mutuelle santé ?",
answers:["À compléter les remboursements des soins","À remplacer la Sécurité sociale","À payer le loyer"],
correct:0
},

{
question:"Jusqu'à quel âge l'école est-elle obligatoire ?",
answers:["16 ans","14 ans","18 ans"],
correct:0
},

{
question:"L'autorité parentale prévoit l'obligation :",
answers:["De protéger et d'éduquer l'enfant","De choisir son métier","De voter à sa place"],
correct:0
},

{
question:"Pour qui l'école est-elle obligatoire ?",
answers:["Pour tous les enfants de 3 à 16 ans","Seulement pour les Français","Seulement pour les garçons"],
correct:0
},

{
question:"Quel diplôme obtient-on à la fin du lycée ?",
answers:["Le baccalauréat","Le brevet","La licence"],
correct:0
},

{
question:"Dans quels établissements scolaires vont les élèves après l'école élémentaire ?",
answers:["Au collège","À l'université","Au lycée"],
correct:0
},

{
question:"Pour qui l'école est-elle obligatoire ?",
answers:["Pour tous les enfants de 3 à 16 ans","Seulement pour les filles","Seulement pour les citoyens français"],
correct:0
},

{
question:"Un enfant inscrit à l'école :",
answers:["Doit suivre les cours régulièrement","Peut venir uniquement quand il veut","N'est pas obligé d'assister aux cours"],
correct:0
},

{
question:"Les enfants qui ne parlent pas français :",
answers:["Ont le droit d'être scolarisés et d'apprendre le français","Ne peuvent pas aller à l'école","Doivent attendre d'apprendre le français avant d'être inscrits"],
correct:0
},

{
question:"Quelle est l'infraction la plus grave ?",
answers:["Le crime","Le délit","La contravention"],
correct:0
},

{
question:"Qui a fondé la Ve République ?",
answers:["Charles de Gaulle","Napoléon","Jules Ferry"],
correct:0
},

{
question:"Que célèbre-t-on le 14 juillet ?",
answers:["La prise de la Bastille","La fin de la guerre","La Constitution"],
correct:0
},

{
question:"Quelle guerre a eu lieu entre 1914 et 1918 ?",
answers:["La Première Guerre mondiale","La Seconde Guerre mondiale","La guerre d'Algérie"],
correct:0
},

{
question:"Pourquoi l'année 1958 est-elle importante ?",
answers:["Création de la Ve République","Début de la Révolution","Fin de la monarchie"],
correct:0
},

{
question:"Quel fleuve coule en France ?",
answers:["La Seine","Le Nil","Le Danube"],
correct:0
},

{
question:"Quelle ville est française ?",
answers:["Lyon","Madrid","Rome"],
correct:0
},

{
question:"Quel océan borde la côte ouest française ?",
answers:["L'océan Atlantique","L'océan Indien","L'océan Pacifique"],
correct:0
},

{
question:"Qu'est-ce que Paris ?",
answers:["La capitale de la France","Une région","Une montagne"],
correct:0
},

{
question:"Quelle est la capitale de la France ?",
answers:["Paris","Marseille","Lyon"],
correct:0
},

{
question:"Sur quel continent se situe la France métropolitaine ?",
answers:["L'Europe","L'Afrique","L'Asie"],
correct:0
},

{
question:"Quelle île est un département d'outre-mer français ?",
answers:["La Réunion","La Corse","La Sicile"],
correct:0
},

{
question:"Combien y a-t-il de régions en France métropolitaine ?",
answers:["13","18","22"],
correct:0
},

{
question:"Quelle ville est un grand port maritime ?",
answers:["Marseille","Clermont-Ferrand","Dijon"],
correct:0
},

{
question:"Quelle est la mer au sud de la France ?",
answers:["La Méditerranée","La mer Noire","La mer Rouge"],
correct:0
},

{
question:"Quelle ville est située au bord de la Méditerranée ?",
answers:["Nice","Lille","Tours"],
correct:0
},

{
question:"Où se situe la Corse ?",
answers:["En mer Méditerranée","Dans l'océan Atlantique","Dans la Manche"],
correct:0
},

{
question:"Quelle chaîne de montagnes sépare la France et l'Italie ?",
answers:["Les Alpes","Les Pyrénées","Le Jura"],
correct:0
},

{
question:"Qui était Molière ?",
answers:["Un dramaturge","Un peintre","Un musicien"],
correct:0
},

{
question:"Qui était Charles Baudelaire ?",
answers:["Un poète","Un scientifique","Un roi"],
correct:0
},

{
question:"Qui était George Sand ?",
answers:["Une écrivaine","Une chanteuse","Une reine"],
correct:0
},

{
question:"Qui était Simone de Beauvoir ?",
answers:["Une philosophe et écrivaine","Une actrice","Une peintre"],
correct:0
},

{
question:"Qui était Albert Camus ?",
answers:["Un écrivain et philosophe","Un chanteur","Un général"],
correct:0
},

{
question:"Qui était Paul Cézanne ?",
answers:["Un peintre","Un musicien","Un acteur"],
correct:0
},

{
question:"Qui était Marc Chagall ?",
answers:["Un peintre","Un député","Un explorateur"],
correct:0
},

{
question:"Qui était Joséphine Baker ?",
answers:["Une artiste et résistante","Une reine","Une scientifique"],
correct:0
},

{
question:"Qui était une chanteuse française célèbre ?",
answers:["Édith Piaf","Marie Curie","George Sand"],
correct:0
},

{
question:"Qu'est-ce que le Louvre ?",
answers:["Un musée","Une cathédrale","Un château"],
correct:0
},

{
question:"Qui était Jean de La Fontaine ?",
answers:["Un fabuliste","Un peintre","Un président"],
correct:0
},

{
question:"Quel écrivain est français ?",
answers:["Victor Hugo","William Shakespeare","Miguel de Cervantes"],
correct:0
},

{
question:"Dans quelle ville se trouve la tour Eiffel ?",
answers:["Paris","Lyon","Bordeaux"],
correct:0
},

{
question:"Quand célèbre-t-on Noël ?",
answers:["Le 25 décembre","Le 1er janvier","Le 14 juillet"],
correct:0
},

{
question:"Qui possède le pouvoir législatif ?",
answers:["Le Parlement","Le Président","Le préfet"],
correct:0
},

{
question:"Qui sanctionne l'auteur d'un vol ?",
answers:["Le juge","Le maire","Le député"],
correct:0
},

{
question:"Qui élit les députés ?",
answers:["Les citoyens","Les sénateurs","Les préfets"],
correct:0
},

{
question:"Qui vote les lois ?",
answers:["Le Parlement","Le Président","Le Premier ministre"],
correct:0
},

{
question:"Qui réside au palais de l'Élysée ?",
answers:["Le Président de la République","Le Premier ministre","Le président du Sénat"],
correct:0
},

{
question:"Combien y a-t-il de départements en France ?",
answers:["101","96","95"],
correct:0
},

{
question:"Qui représente l'État dans un département ?",
answers:["Le préfet","Le maire","Le député"],
correct:0
},

{
question:"Qui dirige la commune ?",
answers:["Le maire","Le préfet","Le sénateur"],
correct:0
},

{
question:"Le Président de la République a-t-il tous les pouvoirs ?",
answers:["Non","Oui","Seulement en temps de guerre"],
correct:0
},

{
question:"Qui est le préfet ?",
answers:["Le représentant de l'État","Le chef du Parlement","Le président du Sénat"],
correct:0
},

{
question:"Quel est le rôle du Parlement ?",
answers:["Voter les lois et contrôler le Gouvernement","Rendre la justice","Commander l'armée"],
correct:0
},

{
question:"Quel est le régime politique de la France aujourd'hui ?",
answers:["Une République","Une monarchie","Un empire"],
correct:0
},

{
question:"Combien d'États font partie de l'Union européenne au 1er janvier 2025 ?",
answers:["27","28","26"],
correct:0
},

{
question:"Quel État n'est pas membre de l'Union européenne ?",
answers:["La Suisse","L'Allemagne","L'Espagne"],
correct:0
},

{
question:"Quelle condition est nécessaire pour voter aux élections européennes ?",
answers:["Être citoyen de l'Union européenne et inscrit sur les listes électorales","Avoir 16 ans","Être fonctionnaire"],
correct:0
},

{
question:"À quelle fréquence les élections européennes sont-elles organisées ?",
answers:["Tous les 5 ans","Tous les 4 ans","Tous les 6 ans"],
correct:0
},

{
question:"Quel pays est un pays fondateur de l'Union européenne ?",
answers:["La France","La Croatie","La Roumanie"],
correct:0
},

{
question:"Quelle est la monnaie utilisée en France ?",
answers:["L'euro","Le franc","Le dollar"],
correct:0
},

{
question:"Qui élit les députés européens ?",
answers:["Les citoyens","Le Président","Les sénateurs"],
correct:0
},

{
question:"Quand célèbre-t-on la Journée de l'Europe ?",
answers:["Le 9 mai","Le 8 mai","Le 14 juillet"],
correct:0
},
];



let current = 0;
let score = 0;



function melanger(tableau){

for(let i=tableau.length-1;i>0;i--){

let j=Math.floor(Math.random()*(i+1));

[tableau[i],tableau[j]]=
[tableau[j],tableau[i]];

}

}




function showQuestion(){


let q = questions[current];


let bonne = q.answers[q.correct];


let reponses=[...q.answers];


melanger(reponses);


q.correct=reponses.indexOf(bonne);



document.getElementById("question").innerHTML=

(current+1)+". "+q.question;



let html="";


reponses.forEach((rep,index)=>{


html+=`

<button onclick="check(${index})">

${rep}

</button>

`;


});



document.getElementById("answers").innerHTML=html;


document.getElementById("next").disabled=true;


}



function check(index){


let boutons=document.querySelectorAll("#answers button");


boutons.forEach(b=>{

b.disabled=true;

});



if(index===questions[current].correct){


boutons[index].style.background="green";

score++;


}else{


boutons[index].style.background="red";


boutons[questions[current].correct]
.style.background="green";


}



updateProgress();


document.getElementById("next").disabled=false;


}





document.getElementById("next").onclick=function(){


current++;


if(current < questions.length){


showQuestion();


}else{


document.getElementById("quiz").innerHTML=`

<h1>✅ Examen terminé</h1>

<h2>
Votre score : ${score} / ${questions.length}
</h2>


<button onclick="location.reload()">

Recommencer

</button>

`;

}



};






function updateProgress(){


let pourcentage=Math.round(

((current+1)/questions.length)*100

);



let barre=document.getElementById("progress-bar");


barre.style.width=pourcentage+"%";


barre.innerHTML=pourcentage+"%";


}





showQuestion();



</script>


</body>

</html>

<h2> Avec  Aggoune Khelifa  </h2> et bon courage a toi 
 <p class="texte-3d">
    Je ne veux pas me réveiller 
    <span class="blink highlight-rich">*-riche-❤️‍🔥💰*</span> 
    et regretter d’avoir été 
    <span class="blink highlight-poor">*😢 -pauvre-😢*</span> 
    en ce qui compte vraiment.
  </p>

  <footer>
    © Aggoune Khelifa - Tous droits réservés ❤️
  </footer>

</body>
</html>

 <div class="contact">
    <p>📧 Email : <a href="mailto:manageraggounekhelifa@gmail.com">manageraggounekhelifa@gmail.com</a></p>
    <p>📞 Téléphone : +33 745331145 </p>
  </div>
      
    </div>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/anchor-js/4.1.0/anchor.min.js" integrity="sha256-lZaRhKri35AyJSypXXs4o6OPFTbTmUoltBbDCbdzegg=" crossorigin="anonymous"></script>
    <script>anchors.add();</script>
