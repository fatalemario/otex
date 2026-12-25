# Otex : politique de confidentialité

Dernière mise à jour : 25 décembre 2026.

Otex n'a pas de serveur. Son auteur ne reçoit et ne collecte aucune donnée.

## Ce qui reste sur ton PC

Tes réglages, tes clés d'IA (chiffrées par Windows), ce qu'Otex retient de toi, la conversation, le journal et la liste des noms de tes fichiers sont enregistrés sur ton PC. La page « Mémoire » permet de voir et d'effacer ce qu'il a retenu.

Pour prévenir qu'une tâche est finie, Otex compare sur place de petites images de certaines fenêtres. Elles ne sont ni enregistrées ni envoyées. Tu peux couper ces alertes dans « Général ».

## Ce qui part sur Internet

Seulement ce qui est nécessaire à ta demande, vers les services que tu as choisis, avec ta propre clé :

- **Fournisseur d'IA** (Groq, Google, NVIDIA, OpenAI ou xAI) : ta demande, la conversation récente, ce qu'Otex a retenu de toi (visible et effaçable dans la page « Mémoire »), le nom des applications ouvertes, les noms de dossiers, raccourcis ou fichiers qui correspondent à ta demande, le résultat de ses actions, et, quand il agit dans une application ou regarde l'écran, le texte affiché et une image de la fenêtre (jamais celle de l'Explorateur de fichiers quand « Garder mes affaires sur mon PC » est activé).
- **Reconnaissance vocale en ligne** : les phrases adressées à Otex, ou dictées après un raccourci ou en réponse à une de ses questions, avec des noms d'applications connues pour mieux les reconnaître. Avec « Écoute sur le PC », elles ne sont envoyées que si ton PC les a mal entendues. Sans « Écoute sur le PC » ni reconnaissance vocale de Windows, chaque phrase captée est envoyée pour y chercher son nom.
- **Voix en ligne** (voix naturelles de Microsoft ou d'OpenAI) : le texte à lire. La voix « Windows » reste sur ton PC.
- **Recherche web et téléchargements** : ta recherche ou l'adresse demandée.
- **Mises à jour** (hors version Microsoft Store) : une question à GitHub pour connaître la dernière version.

« Garder mes affaires sur mon PC » est activé d'origine (page « Général »). Les autres noms de tes fichiers et dossiers, le titre de tes fenêtres et ton nom d'utilisateur Windows (dans les chemins de fichiers) ne partent alors pas. Otex te demande avant de montrer à l'IA le contenu d'un fichier, la liste d'un dossier ou le résultat d'une commande qui regarde dans tes fichiers. Si tu coupes ce réglage, les noms de tes dossiers et raccourcis du Bureau et de Documents, le titre des fenêtres et tes applications les plus utilisées accompagnent chaque demande.

Quand Otex regarde l'écran, l'image contient tout ce qui y est affiché. Quand il ouvre une page web à ta demande, le résultat de cette action est aussi transmis à l'IA. Quand il monte une vidéo, le montage se fait sur ton PC ; une planche d'au plus 16 petites images de ta vidéo est montrée à l'IA pour choisir les moments forts et le titre. Avec « Garder mes affaires sur mon PC », Otex te le demande d'abord ; si tu refuses, il choisit seul, sans rien envoyer.

**Images et musiques libres** : quand tu demandes une vidéo sans donner de fichier, Otex cherche le sujet sur Openverse et Wikimedia Commons et télécharge ce qu'il garde. Les images trouvées, publiques, sont montrées à l'IA pour les trier.

**M'aider quand je bloque** (page « Général », coupé tant que tu n'as pas accepté) : Otex suit sur ton PC, sans rien enregistrer, le nom de l'application et le titre de la fenêtre active. Quand tu sembles bloqué, et seulement là, l'application, le titre, le message d'erreur et la recherche web correspondante partent vers ton fournisseur d'IA et le moteur de recherche. Il ignore, d'après leur nom ou leur titre, les gestionnaires de mots de passe, les pages de connexion, de compte, de banque et de paiement, les messageries, les e-mails et la navigation privée, et toute fenêtre qui contient un champ de mot de passe.

**Filmer une appli** : seulement après ton accord, à chaque fois. L'enregistrement reste sur ton PC ; pour faire la visite et choisir les moments, des images de cette fenêtre sont montrées à l'IA.

Chaque service applique sa propre politique de confidentialité.

## Le micro

Dans les réglages « Voix », tu peux choisir « Raccourci seulement » ou « Coupé » : le micro reste alors fermé tant que tu ne le demandes pas. « Écoute sur le PC » reconnaît ta voix sur ton ordinateur, avec un modèle téléchargé une fois (GitHub et Hugging Face). Pendant 40 secondes après un échange, une phrase qui s'adresse clairement à Otex est comprise même sans son nom, sauf quand un autre programme utilise le micro (appel). Pour ignorer les voix qui sortent de tes haut-parleurs, Otex suit le volume joué par le PC, sans enregistrer ni envoyer ce son.

## Contact

Ouvre une demande sur https://github.com/fatalemario/otex/issues
