Cette application permet de créer un formulaire controller. Il ne se contente pas de recevoir du texte, il vérifie aussi que les informations sont correctes.

<img width="1920" height="1080" alt="Screenshot (116)" src="https://github.com/user-attachments/assets/89e0884b-e6a1-493c-8bdf-e431a6e7d8fa" />
<img width="1920" height="1080" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/51ae67f5-3892-4b16-b581-b7509fedb4d7" />
<img width="1920" height="1080" alt="Screenshot (118)" src="https://github.com/user-attachments/assets/45f694c2-c121-4527-8c39-5d4f7e1acc12" />

* Explication des composants :

 1. La saisie et le contrôle
TextFormField : C'est une zone de texte améliorée. Elle possède un validator (un vérificateur). Par exemple, pour l'e-mail, le code regarde s'il y a bien un "@" et un ".". Si ce n'est pas le cas, un message d'erreur rouge s'affiche automatiquement.

TextEditingController : C'est comme une petite télécommande liée à chaque champ. Elle permet de récupérer le texte tapé par l'utilisateur (ex: _nameController.text).

2. Les choix et options
RadioListTile : Ce sont les boutons ronds pour les choix exclusifs (on ne peut choisir qu'un seul genre).

SwitchListTile : Un interrupteur pour dire "Oui" ou "Non" à l'abonnement.

ListView : Au lieu d'une simple colonne, on utilise une liste pour que l'utilisateur puisse faire défiler l'écran si le formulaire est long (pratique sur petit téléphone).

3. La validation finale (_formKey)
GlobalKey<FormState> : C'est l'identifiant unique du formulaire.

Quand on clique sur "Soumettre", la fonction _formKey.currentState!.validate() est appelée. Elle interroge tous les champs : "Es-tu valide ?".

Si tout est OK, une SnackBar (un petit message noir en bas de l'écran) s'affiche pour confirmer l'envoi.

* Capture de l'app :
  <img width="1920" height="1080" alt="Screenshot (122)" src="https://github.com/user-attachments/assets/8bf4b2b0-46ff-45b1-89fc-29a5341bc309" />

  
   <img width="1920" height="1080" alt="Screenshot (98)" src="https://github.com/user-attachments/assets/f302b9b7-7093-425f-b754-0be0d83f6e3c" />
