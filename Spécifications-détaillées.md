# Spécifications détaillées
## Page d'accueil

## Page de contact 
Champs : 
- Prénom et nom
- Adresse e-mail
- Numéro de téléphone
- Entreprise 
- Motif de votre demande 
- Message pour décrire la situation

## BDD des clients
La page doit contenir les champs suivants pour chaque client :
- Nom
- Prénom
- Numéro de téléphone
- Email
- Age
- Statut professionnel --> liste déroulante avec :
  - En formation
  - En emploi
  - Sans-emploi
  - Sans formation
- Journal qui contient :
  - Types de prestations 
  - Durée et date de la consultation  
  - Date d’échéance 
  - Note personnelle
  - attacher questionnaires ou cv ou autre outils de travail ??

## Boutons de la navbar
Un bouton par page et un bouton dossier appelé "service" qui contient :
- Orientation scolaire et professionnelle
- Coaching
- Formation
- Transitions
- Conseils en emploi

## Page admin
Pouvoir remplir la page avec du texte, faire de la mise en forme et ajouter des liens, images et vidéos

Utilisation de [GrahamCampbell/Laravel-Markdown](https://github.com/GrahamCampbell/Laravel-Markdown) pour créer un éditeur de texte au format markdown

Et création d'une page dédié à la mise en ligne d'images

## Couleurs
Couleurs à utiliser :
- `#4e42f5`
- `#42f5b6`

## Infos logo
`Je pense au nom de « carrière, change & orientation » avec un dessin de différents chemins qui montrent les possibles en termes de formations, professions et carrières`
source logo actuel : <a href="https://www.google.com/search?q=logo+multi+path&tbm=isch&ved=2ahUKEwi5-bKFlsz8AhUWmycCHbE6AUYQ2-cCegQIABAA&oq=logo+multi+path&gs_lcp=CgNpbWcQA1C1CFjvCWDbC2gAcAB4AIABOogBOpIBATGYAQCgAQGqAQtnd3Mtd2l6LWltZ8ABAQ&sclient=img&ei=803FY_mzDpa2nsEPsfWEsAQ&bih=731&biw=1536&rlz=1C1CHBD_frCH1019CH1019#imgrc=qBKQdsBl7Z0UnM">lien Google image</a>

## Mise en page de base
`Je souhaite que l’image soit séparée du texte, pour avoir un effet aéré et plus compréhensible.`

## Bibliothèques utilisées

| Nom | Version | Lien |
| --- | --- | --- |
|Laravel Framework | 9.44.0 | https://github.com/laravel/framework |
|Boostrap Framework | 5.1.3 | https://getbootstrap.com/docs/5.1/getting-started/introduction/#css |
|propaganistas/laravel-phone | 4.4.0 | https://github.com/Propaganistas/Laravel-Phone |
|egulias/EmailValidator | 3.2.1 | https://github.com/egulias/EmailValidator |
|GrahamCampbell/Laravel-Markdown | 14.0.0 | https://github.com/GrahamCampbell/Laravel-Markdown |

## Nomenclature
| Nom de la page | Nom du controlleur | Implémenté | Nom de la vue | Implémenté |
| --- | --- | --- | --- | --- |
|page "à propos de nous" | AboutController.php | <ul><li>- [x] </li><ul> | about.blade.php | <ul><li>- [x] </li><ul> |
|pages de gestion des clients | ClientController.php |<ul><li>- [x] </li><ul> | clients.clients.blade.php<br /> clients.create.blade.php<br /> clients.edit.blade.php<br /> clients.show.blade.php |<ul><li>- [x] </li><ul> |
|page "coaching" | CoachingController.php |<ul><li>- [x] </li><ul> | coaching.blade.php |<ul><li>- [x] </li><ul> |
|page de contact | ContactUsFormController.php |<ul><li>- [x] </li><ul> | contact.blade.php |<ul><li>- [x] </li><ul> |
|pages du CMS | EditorController.php |<ul><li>- [x] </li><ul> | editors.edit.blade.php<br /> editors.index.blade.php |<ul><li>- [x] </li><ul> |
|page "formation" | FormationController.php |<ul><li>- [x] </li><ul> | formation.blade.php |<ul><li>- [x] </li><ul> |
|page "accueil"	| HomeController.php | <ul><li>- [x] </li><ul> | welcome.blade.php | <ul><li>- [x] </li><ul> |
|page de gestion des images | ImageController.php | <ul><li>- [x] </li><ul> | image-form.blade.php | <ul><li>- [x] </li><ul> |
|page "stage immersif" | ImmersiveCourseController.php | <ul><li>- [x] </li><ul> | immersiveCourse.blade.php |<ul><li>- [x] </li><ul> |
|page "conseils en emploi" | JobCounselingController.php | <ul><li>- [x] </li><ul> | jobCounseling.blade.php |<ul><li>- [x] </li><ul> |
|page "orientation scolaire et professionnelle"	| OSPController.php | <ul><li>- [x] </li><ul> |osp.blade.php |<ul><li>- [x] </li><ul> |
|page "transition" | TransitionController.php | <ul><li>- [x] </li><ul> | transition.blade.php |<ul><li>- [x] </li><ul> |
|pages de gestion du login | UserController.php | <ul><li>- [x] </li><ul> | users.changepassword.blade.php<br /> users.login.blade.php<br /> users.register.blade.php |<ul><li>- [x] </li><ul> |