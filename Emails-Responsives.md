Newletter Responsive
Edit
Les facteurs à prendre en compte

Une newsletter responsive doit s'adapter à tous les types d'écran et donc toutes les différents clients bureau/web mail.
Toutes les newsletters ont été testés sur les différents clients suivants :

    Outlook
    Gmail
    Yahoo
    Client natif mail iPhone (3GS, 4 et 5)
    Client natif mail Android (Nexus 4-5, Galaxy S3)
    Hotmail

Edit
Comment faire ?

Pour faire ceci, déjà il faut rajouter dans la balise <head> :

<meta name="viewport" content="width=device-width" />
<meta content="width=device-width">

Ensuite il faut mettre le style directement après la balise <title>, ce sont les styles qui seront utilisés seulement lorsque la newsletter est vue sur un téléphone.

<style type="text/css">
    @media only screen and (max-width: 640px) {

    }
</style>

Comme la taille de l'iPhone est de 320px, je conseille de prendre cette dimension pour adapter une newsletter sur mobile et de cacher ce qui est inutile avec une classe noMobile.
De même je conseille de mettre la hauteur des images en automatique pour éviter les étirements de celle-ci.

<style type="text/css">
    @media only screen and (max-width: 640px) {

        /* general */
        img{ height:auto; }
        table[class=w600], td[class=w600], img[class=w600] { width:320px !important; margin: auto !important;}
        table[class=noMobile], td[class=noMobile], img[class=noMobile] { display:none !important; }

    }
</style>

Tous les tableaux doivent avoir une classe (en l'occurence ici w600) ainsi que les td et les images, en somme tout ce que l'on souhaite modifier sur téléphone.

Ensuite pour la balise <body>, il y a une petite astuce pour éviter que la newsletter soit ferrée à gauche sur iPhone, la voici :

<body style="margin:0px; padding:0px; min-width: 100%; background-color:#f2f5f5; -webkit-text-size-adjust: none">

Il faut ensuite faire un <table> qui contiendra tous les tableaux de la newsletter, ce table doit avoir le style *text-align:center*> pour encore éviter le bug sur iPhone :

<table width="100%" cellpadding="0" cellspacing="0" border="0" class="w600" bgcolor="#f2f5f5" align="center" style="text-align:center;">
<tr>
<td width="600" class="w600" align="center">
<!-- début news -->

Pour qu'Android prenne en compte la version responsive de l'email et lorsque qu'un tableau contient plus qu'une seule colonne, il faut faire plusieurs <table> à l'intérieur d'un <td> et les ferrer tous à gauche sauf le dernier qui doit être à droite.

<table width="600" border="0" cellspacing="0" cellpadding="0" class="w600" align="center" bgcolor="#FFFFFF">
  <tr>
      <td width="25" class="noMobile"></td>
    <td width="550">

        <table width="120" border="0" cellpadding="0" cellspacing="0" align="left" class="imgNews" style="border:1px solid #FFFFFF">
            <tr>
                <td width="104" class="imgNews" style="mso-table-lspace:0;mso-table-rspace:0;"><a href="#" target="_blank" style="color:#FFFFFF;"><img src="http://www.cadremploi.fr/htm/emailings/2013_zoom_formation_anglais/images/s_amuser_en_anglais.jpg" alt="." width="104" border="0" style="display:block;" class="imgNews"></a></td>
                <td width="18" class="noMobile"></td>
            </tr>
        </table>

        <table width="426" border="0" cellpadding="0" cellspacing="0" align="right" class="texteVisuel" style="border:1px solid #FFFFFF">
            <tr>
                <td width="428" valign="top" class="texteVisuel" style="font-family:Arial, Helvetica, sans-serif;font-size:14px;color:#454647; mso-table-lspace:0;mso-table-rspace:0;"><span class="texteVisuel" style="font-family:Arial, Helvetica, sans-serif;font-size:14px;color:#454647;">Lorem ipsum dolor sit amet.</span></td>
            </tr>
        </table>

    </td>

    <td width="25" class="noMobile"></td>
  </tr>
</table>

Seulement en corrigeant les problèmes sur Android, cela provoque un bug sur Outlook, voici la solution :

    Rajouter un border-collapse: collapse dans la balise <style>

table {border-collapse: collapse;}

Ce style ne doit pas être placé dans les media queries.

Ensuite, quand l'email a plus d'une colonne et que donc nous devons faire des tableaux imbriqués, il faut que chaque table contiennent ce style :

style="border:1px solid #FFFFFF" 


La couleur est bien sûre à changer, de même il faut enlever 2px au width du tableau.

Ensuite il faut rajouter ce style dans le premier td de chaque tableau imbriqué :

style="mso-table-lspace:0;mso-table-rspace:0;" 

Et voilà, normalement le mail est 100% responsive partout !

Ps: vous pouvez voir cet exemple en application dans le morceau de code situé plus haut avec un tableau imbriqué.
Edit
Boutons :

https://buttons.cm/
Edit
Spécificité technique d'intégration (Bmobile)

Clients : But, Camaieu, Vertbaudet, Boulanger, Air France, ...

Quelques points techniques :
code de l'emailing 500Ko max / poids du code 103ko
Sur Gmail, le fichier html ne doit pas excéder 102ko et les colonnes des tableaux ne doivent pas être plus grandes que 300px.
Bibliothèque "spamassassin" pour les textes à éviter http://spamassassin.apache.org/

A tester : Menu Burger fluide, des visuels produits avec images détails et 1 clic push pour des actions de contacts mail, tels, ...

    http://dartagnan.io/fr

Edit
Problème Résolution/Echelles sur taille en pixel sur Outlook

<!--[if gte mso 9]>

  <xml>
      <o:OfficeDocumentSettings>
           <o:AllowPNG/>
           <o:PixelsPerInch>96</o:PixelsPerInch>
    </o:OfficeDocumentSettings>
  </xml>

<![endif]-->

https://litmus.com/community/discussions/151-mystery-solved-dpi-scaling-in-outlook-2007-2013
Edit
Sélécteur ~ Tilde

*[class~="w100%"]

Permet de cibler tous les attributs qui a la valeur « w100% » (même les attributs ayant des valeurs multiples)
http://code.tutsplus.com/fr/tutorials/the-30-css-selectors-you-must-memorize--net-16048
Edit
Uniformisé la taille de la police

-ms-text-size-adjust
-webkit-text-size-adjust

https://developer.mozilla.org/fr/docs/Web/CSS/text-size-adjust
Edit
Optimisé le rendu de l’image (même agrandie)

-ms-interpolation-mode:bicubic;
https://developer.mozilla.org/fr/docs/Web/CSS/Image-rendering

format Retina : https://www.alsacreations.com/astuce/lire/1730-retina-trick-compressive-images-resolution-picture-img-srcset-responsive.html
Edit
Supprimer les espaces autour des tables sur Outlook

mso-table-lspace:0pt;mso-table-rspace:0pt;

https://www.campaignmonitor.com/blog/email-marketing/2012/04/removing-spacing-from-around-tables-in-outlook-2007-and-2010/
Edit
Utiliser le line-height sur Outlook

mso-line-height-rule


https://www.emailonacid.com/forum/viewthread/490/
Commentaire conditionnel pour cibler Outlook (et une version spécifique)

<!--[if gte mso 9]>
<![endif]-->

http://templates.mailchimp.com/development/css/outlook-conditional-css/
Edit
Reset le style d’Outlook

#outlook a {padding:0;color:inherit;}
.ExternalClass {width:100%;display:block!important;line-height:100%;}
.ExternalClass *, .ExternalClass p, .ExternalClass span, .ExternalClass font, .ExternalClass td, .ExternalClass div {line-height:100%;}
.ExternalClass fieldset {margin-right:0!important;margin-left:0!important;}


http://templates.mailchimp.com/development/css/client-specific-styles/
Edit
Bord arrondie sur Outlook

<!--[if mso]>

     <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word" href="#" style="height:60px;v-text-anchor:middle;width:300px;" arcsize="7%" stroke="f" fillcolor="#fd7c5e">
     <w:anchorlock/>
     <center>

<![endif]-->
<!--[if mso]>

     </center>
</v:roundrect>

<![endif]-->

Construction de forme vectorielle avec le langage Outlook
http://www.htmlgoodies.com/beyond/xml/article.php/3473491/VML-Vector-Markup-Language.htm
Edit
Background image dans les emails

https://www.campaignmonitor.com/blog/email-marketing/2010/12/updated-applying-a-background-image-to-html-email/
https://litmus.com/blog/the-ultimate-guide-to-background-images-in-email

Générateur de codes pour le background image des mails : https://backgrounds.cm/
Edit
Marge entre les tables ou saut de ligne

Pour rajouter de l’espace entre deux bloc de contenu l’un en dessous de l’autre, plutôt qu’utiliser un <TD> ou <TABLE> vide, on utiliser les padding qui sont compatible tous client mails, mais exclusivement sur la balise <TD>
Edit
Utiliser les polices web

- Mettre dans le <HEAD> la balise link correspondant à la police web, exemple : <link href='https://fonts.googleapis.com/css?family=Open+Sans+Condensed:700' rel='stylesheet' type='text/css'>
Sur le texte :
- Sur le <TD> qui englobe le texte, ajouter dans l’attribut style une font-family avec un police « safe » exemple : <td style="font-family:arial,sans-serif;> (ainsi le texte ne sera pas en Times si le client mail n’est pas supporté)
- Puis sur le texte ajouter une balise <SPAN> avec, dans l’attribut style, la font-family correspondant à la police web.
exemple : <span style="font-family:'Open Sans Condensed',arial,sans-serif !important;>
Edit
Ressources Web et Veille
https://litmus.com/blog/
https://www.campaignmonitor.com/blog/
http://templates.mailchimp.com/
http://blog.mailchimp.com/
http://www.emailonacid.com/blog
https://explore.reallygoodemails.com/2017-email-design-trends-5911f819e7b2
Edit
Optimisation des images

Les formats des images a utilisé sont, de préférence, des JPG pour les photos et du PNG 8bit pour les illustrations/picto. Le GIF est a utilisé que pour les clients mails Lotus notes.
Edit
Optimisation des JPG

    Sur Photoshop aller sur le menu : Image > Réglages > Isohélie
    Mettre les niveaux au minimum et augmenté jusqu'à avoir un rendu acceptable.
    Aller sur : Fichier > Enregistrer pour le Web et les périphériques et choisir JPG
    Mettre la qualité au minimum, Zoomer pour voir le bruit et augmenter jusqu'à avoir un rendu acceptable (bis).

Edit
Optimisation des PNG

    Pour PC : http://pnggauntlet.com/
    https://shrinkme.app/
    Pour Mac : https://imageoptim.com/

Edit
Tester son email

Pour tester l'email, j'utilise le site putsmail qui permet de s'envoyer des newsletters : http://putsmail.com/
Emailonacid : http://www.emailonacid.com/
Litmus : https://litmus.com/
Edit
Délivrabilité de l'email

Ne sont pas pris en compte le poids et le nombres des images
Mais le poids de l'html est pris en compte. Donc ne pas hésité à linéarisé le code (minification safe).
Avoir un bon ratio image/texte (50/50 ?)
Selon Spam Assassin pour mesurer le ration : 1 caractère = 1 pixel.
Edit
Tester son la délivrabilité de l'email

Spam Assassin : http://spamassassin.apache.org/
Edit
Ressources

En général : http://www.alsacreations.com/tuto/lire/1533-un-e-mail-en-html-responsive-multi-clients.html

Pour Outlook :
http://www.emailonacid.com/blog/details/C13/removing_unwanted_spacing_or_gaps_between_tables_in_outlook_2007_2010
http://www.emailonacid.com/blog/details/C13/horizontal_spacing_issues_in_outlook_2007_and_2010

Pour iPhone : https://gist.github.com/puzzleland/7875785

Edit
Les vidéos

Les tests ici : #49175
Attention : Pour des questions de sécurité, le client mail d'iOS8 ne prend plus en compte les vidéos sur les emailings
Edit
Intégration pour Selligent

Lorsqu'on intègre les emails responsives destinés a être envoyé via Selligent, évitez de mettre des symboles ~ dans le selecteur. Ce symbole fait buguer le code source...

exemple :

*[class~="mj-column-per-45 outlook-group-fix"]{
  width:100% !important;
 }

Edit
Remarques

    Yahoo limite la largeur à 600px, la bannière sur le côté passe toujours par dessus l'emailing.
    Ne jamais mettre du texte ou un espace avant le <DOCTYPE>
    Vaut mieux ne pas mettre de alt, plutôt que de mettre un alt vide
    Les typo web sont acceptées que par les Client mobile

Edit
Exemples

http://reallygoodemails.com/

    code source de plus de 400 mails

http://www.figaroclassifieds.com/htm/emailing/2016/bmobile/harrys.html
Avec javascript pour afficher les images sur background dégradé : http://www.figaroclassifieds.com/htm/emailing/2016/bmobile/figtree.html
Edit
Problèmes connus

Sur Yahoo/IE, lorsqu'on utilise un max-width, des scrollbars peuvent apparaitre
Solution :
Ajouter dans le style (attention ! visible!important ne doit pas comporter d'espace) :

  @media screen yahoo {

     div {
       overflow: visible!important;
       -ms-overflow-style:-ms-autohiding-scrollbar;
     }

  }

Sur certains vieux iphones, avec le client native, le mail peut être aligné à gauche laissant un espace blanc sur le côté droit
Solution :
Mettre dans la balise head la balise :

<meta name="x-apple-disable-message-reformatting" />
