Webflow
Edit
Les liens

    Les tutoriaux : https://help.webflow.com/tutorials
    Les interactions : https://interactions.webflow.com/

Edit
Les bases

    Créer une navBar : https://university.webflow.com/article/navbar
    dropdown dans une nav : https://university.webflow.com/article/dropdown

Edit
Les vidéos

    Créer une anim : https://help.webflow.com/video-tutorial/scroll-trigger-interaction
    Ajouter du code à webflow : https://help.webflow.com/lesson/custom-code
    Hover effect transition sur un bouton : https://help.webflow.com/lesson/hover-states
    Ouvrir lightbox : https://university.webflow.com/article/how-to-make-a-custom-lightbox-with-webflow-interactions
    Menu ou animation logos : https://www.loom.com/share/44b02ebaf887417f923ca5ae3d218dc6
    click bouton show paragraph : https://interactions.webflow.com/click-to-show-content-video

Edit
Les projets pouvant être dupliqués :

Les menus :
https://webflow.com/website/Custom-Hamburger-Menus ou https://webflow.com/website/The-Burger-animation

ui kit :
https://webflow.com/website/Leafee-UI-Kit

interactions boutons :
https://webflow.com/website/Daily-Direction-Micro-Interactions
https://webflow.com/website/Lottie-Buttons

modal box :
https://webflow.com/website/Mecca83-Music-Site
https://webflow.com/website/Click-Expander
https://webflow.com/website/8-Client-Dashboard-Template-ZERO-CODE

apparition et disparition header :
https://webflow.com/website/carone

Filtres :
https://webflow.com/website/mixitup-filtering

F.A.Q :
https://webflow.com/website/A-Smpley-Way-of-Doing-Things

CountDown :
https://webflow.com/website/Project-Countdown

Forms :
https://webflow.com/website/Multi-Step-Form

Template 1 page :
https://webflow.com/website/Krunch-Agency-Landing-Page-Template
https://webflow.com/website/weatherzip
https://webflow.com/website/gorimmerman
Edit
Les astuces

    Pour avoir un effet parallaxe sur un fond, il suffit de lui mettre une position "fixed" au "background". Pour aller plus loin : http://www.alsacreations.com/astuce/lire/1417-effet-parallaxe.html

Edit
L'ajout d'email pour l'utilisateur ou l'admin après un formulaire

    Ajouter un Zap : https://zapier.com/app/dashboard -> MAKE A ZAP!
    Configurer le Zap en le connectant avec le compte Webflow et le lier au site voulu

Edit
Comment créer un formulaire

    Aller sur webflow, créer dans la partie design un form avec un Form name en post
    Aller sur la partie settings > form : Reply To Address: {{Name}}<{{Email}}, rien dans email template.
    Publier le projet
    Tester le formulaire en ligne (ne fonctionne pas en visualisation)
    Retourner dans les settings pour voir si 1 ligne s'est bien ajouté dans la base webflow
    exporter le projet, le mettre sur htm et retester
    Aller sur zappier, créer la liaison avec webflow. Retester le formulaire, il est cette fois enregistré en base et envoie d'un mail

Form variables allow you to dynamically customize the text that populates the notification fields, and include:

    {{siteName}}
    {{formName}}
    {{formData}} (A list of all of the form fields in the submission)
    {{formDashboardUrl}}

Ne pas oublier la déclaration du site pour le captcha https://www.google.com/recaptcha/admin/create sur le compte pwe.figaro@gmail.com
Edit
Dupliquer une landing page en utilisant le form de webflow

    bien garder la balise suivante :

    <html data-wf-page="..." data-wf-site="...">

    autour du formulaire, mettre la div suivante

    <div id="ContactForm" class="form-warpper w-form">

    dans le form, garder class="formulaire-settings"
