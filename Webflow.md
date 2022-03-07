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

Simulateur : 
https://jquery-calculator.webflow.io/
https://webflow.com/website/Calculator-jug3qtnl

circular text : 
https://webflow.com/website/Trendy-AF-Circular-Text

step progress : 
https://webflow.com/website/Trendy-AF-Circular-Text

Calendar : 
https://webflow.com/website/Minimal-Viable-Portfolio-for-Freelance-Business-Month-2020



Template 1 page :
https://webflow.com/website/Krunch-Agency-Landing-Page-Template
https://webflow.com/website/weatherzip
https://webflow.com/website/gorimmerman
https://webflow.com/website/Webflow-Cloneable-Template-CLONE

Modèles : 
https://webflow.com/templates/free-website-templates
https://webflow.com/websites/popular?c=1

--
https://webflow.com/website/Stacking-CMS-Slider-ktvsm6ak
https://webflow.com/website/matteofabbiani
https://webflow.com/website/Shuttercrate-Template-or-Jetboost
https://webflow.com/website/Crystal-landing-page-template
https://webflow.com/templates/html/toystore-retail-website-template
https://webflow.com/templates/html/momentum-marketing-website-template
https://webflow.com/website/FAQ-Accordions-Webflow-Cloneable-Template-BRIX-Templates
https://webflow.com/website/oculus-demo

___

https://webflow.com/website/Full-Height-Funky-Accordions
https://webflow.com/website/Carousel-Slider-Collection
https://webflow.com/website/relume-timeline-cloneable
https://webflow.com/website/CSS-outlines-and-Focused-keyboard
https://webflow.com/website/Mass-Ecommerce-Template
https://webflow.com/website/NSIDE-or-Cloneable-CMS-Template
burger : https://webflow.com/website/pnw-full-screen-menu-simple?ref=showcase-search&searchValue=burger
burger : https://webflow.com/website/Animated-Menu-Button?ref=showcase-search&searchValue=burger
burger : https://webflow.com/website/Drake-Hero-Section

___
job board : https://cms-job-board-2.webflow.io/
Trop beau : https://webflow.com/website/COVILLA-Cloneable-CMS-Template
UI KIT : https://webflow.com/website/Prospero-Ecommerce-UI-Kit
compteur : https://webflow.com/website/virtual-register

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

Ne pas oublier la déclaration du site pour le captcha https://www.google.com/recaptcha/admin/create sur le compte ...@gmail.com
Edit
Dupliquer une landing page en utilisant le form de webflow

    bien garder la balise suivante :

    <html data-wf-page="..." data-wf-site="...">

    autour du formulaire, mettre la div suivante

    <div id="ContactForm" class="form-warpper w-form">

    dans le form, garder class="formulaire-settings"


Du code dans les settings 👍 

    <meta name="robots" content="max-snippet:160, max-image-preview:standard, max-video-preview:6">
    <style>
    
    .w-webflow-badge{
    display:none !important; 
    }
 
  
    .w-richtext figure > div::before {
    cursor:pointer !important;
    }
  
    #btn_contact {
    cursor:pointer;
    }
  
    @media (max-width:479px) {
  
    .expertise-endetail figure {
    max-width:100% !important;
    }
  
    .expertise-endetail img {
    display:none;
    }
  
    .expertise-endetail a img {
    display:block;
    width:auto;
    height:42px;
    }

    }
    </style>

    <script>
    document.addEventListener('DOMContentLoaded', function(){
    var top = document.getElementById('btn_top')
    top.addEventListener('click', function(e) {
				var scrollTo = '#top'; // retrieve the hash using .attr()

        if (scrollTo != null && scrollTo != '') {
            $('html, body').animate({
                scrollTop: $(scrollTo).offset().top
            }, 500);
        }
    })
		var contact = document.getElementById('btn_contact')
    contact.addEventListener('click', function(e) {
				var scrollTo = '#contact'; // retrieve the hash using .attr()

        if (scrollTo != null && scrollTo != '') {
            $('html, body').animate({
                scrollTop: $(scrollTo).offset().top
            }, 500);
        }
    })
    var contact_menu = document.getElementById('btn_contact_menu')
        contact_menu.addEventListener('click', function(e) {
				var scrollTo = '#contact'; // retrieve the hash using .attr()

        if (scrollTo != null && scrollTo != '') {
            $('html, body').animate({
                scrollTop: $(scrollTo).offset().top
            }, 500);
        }
    })
    })
    </script>

    <!-- Start of HubSpot Embed Code -->
    <script type="text/javascript" id="hs-script-loader" async defer src="//js.hs-scripts.com/5485074.js"></script>
    <!-- End of HubSpot Embed Code -->

---

    <script type="text/javascript">   var gdprAppliesGlobally=!1;function addFrame(){if(!window.frames.__cmpLocator)if(document.body){var
     a=document.body,e=document.createElement("iframe");e.style="display:none",e.name="__cmpLocator",a.appendChild(e)}else 
    setTimeout(addFrame,5)}function stubCMP(a,e,n){if(__cmp.a=__cmp.a||[],!a)return __cmp.a;"ping"===a?n({gdprAppliesGlobally:gdprAppliesGlobally,cmpLoaded:!1},!0):__cmp.a.push([a,e,n])}function cmpMsgHandler(d){var p="string"==typeof d.data,a=p?-1!==d.data.indexOf("__cmpCall")?JSON.parse(d.data):{}:d.data;if(a.__cmpCall){var c=a.__cmpCall;window.__cmp(c.command,c.parameter,function(a,e){var n={__cmpReturn:{returnValue:a,success:e,callId:c.callId}};d.source.postMessage(p?JSON.stringify(n):n,"*")})}}addFrame(),"function"!=typeof __cmp&&(window.__cmp=stubCMP,__cmp.msgHandler=cmpMsgHandler,window.addEventListener?window.addEventListener("message",cmpMsgHandler,!1):window.attachEvent("onmessage",cmpMsgHandler));</script>
    <script id="tc_script_261_1" src="https://www.chandago.com/aclib/aclistener.js"></script>
    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
    new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
    j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
    'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-P2KXVSQ');</script>
    <!-- End Google Tag Manager -->
    <meta name="robots" content="max-snippet:160, max-image-preview:standard, max-video-preview:6">
    <link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/ion-rangeslider/2.1.2/css/ion.rangeSlider.min.css">
    <link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/ion-rangeslider/2.1.2/css/ion.rangeSlider.skinFlat.min.css">
    <style>
    /* Overrides for range slider skin */
    .irs {
    height: 40px;
    margin-top: 15px;
    margin-bottom: 30px
    }
    .irs-with-grid {
    height: 85px
    }
    .irs-line {
    height: 12px;
    top: 35px;
    
    }
    .irs-line-left {
    height: 12px;
    background-position: 0 -30px
    }
    .irs-line-mid {
    height: 12px;
    background-position: 0 0
    }
    .irs-line-right {
    height: 12px;
    background-position: 100% -30px
    }
    .irs-bar {
    height: 12px;
    top: 35px;
    background-position: 0 -60px;
    background-color: #6c33da;
    background-image: none;!important
    }
    .irs-bar-edge {
    top: 35px;
    height: 12px;
    width: 15px;
    background-color: #edd580;
    background-image: none !important;
    -webkit-border-top-left-radius: 4px;
		-webkit-border-bottom-left-radius: 4px;
		border-top-left-radius: 4px;
		border-bottom-left-radius: 4px
    }
    .irs-line-mid, .irs-bar-edge, .irs-slider {
    background: url(https://assets.website-files.com/5e0a0312ad6bad7928bfddd0/5e0df6e81520076fff7b5f1d_sprite-skin-flat3.png) no-repeat;
    background-size : cover;
    }
    .irs-line-right {
    background: url(https://assets.website-files.com/5e0a0312ad6bad7928bfddd0/5e0df6e81520076fff7b5f1d_sprite-skin-flat3.png) repeat-x;
    background-position-y:-180px;    
    }
    .irs-line-left, .irs-bar {
    background: url(https://assets.website-files.com/5e0a0312ad6bad7928bfddd0/5e0df6e81520076fff7b5f1d_sprite-skin-flat3.png) repeat-x;
    background-position-y:-60px;    
    }
    .irs-line {
    border: 1px solid #707070;
    border-radius: 11px;
    }
    .irs-bar {
    border-top: 1px solid #707070;
    border-bottom: 1px solid #707070;
    }

  
    .irs-shadow {
    height: 3px;
    top: 35px;
    background: #000;
    opacity: .25
    }
    .lt-ie9 .irs-shadow {
    filter: alpha(opacity=25)
    }
    .irs-slider {
    width: 25px;
    height: 25px;
    top: 29px;
    background-position: 0 -120px;
    background-image: none;
    background-color: #fff;
    border-radius: 100%;
    border:1px solid #707070;
    transition: background-color 200ms ease-in
    }
    .irs-slider.state_hover,
    .irs-slider:hover {
    width: 25px;
    height: 25px;
    top: 29px;
    background-position: 0 -120px;
    background-image: none;
    background-color: #fff;
    border-radius: 100%;
    border:1px solid #707070;
    }
    .irs-min,
    .irs-max {
    color: #999;
    font-size: 0.9em;
    line-height: 1em;
    text-shadow: none;
    top: 0;
    padding: 5px;
    margin-bottom: 25px;
    background: #e1e4e9;
    -moz-border-radius: 4px;
    border-radius: 4px
    }
    .irs-from,
    .irs-to,
    .irs-single {
    color: #fff;
    font-size: 0.9em;
    line-height: 1em;
    text-shadow: none;
    padding: 5px;
    margin-bottom: 25px;
    background: #edd580;
    -moz-border-radius: 4px;
    border-radius: 4px
    }
    .irs-from:after,
    .irs-to:after,
    .irs-single:after {
    position: absolute;
    display: block;
    content: "";
    bottom: -5px;
    left: 50%;
    width: 0;
    height: 0;
    margin-left: -3px;
    overflow: hidden;
    border: 3px solid transparent;
    border-top-color: #edd580;
    }
    .irs-grid-pol {
    background: #e1e4e9
    }
    .irs-grid-text {
    color: #999
    }
    /* Getting rid of that ugly textarea resize-corner */
    textarea {
    resize: none
    }
    /* textarea scrollbar fixings */
    textarea.area.field.w-input::-webkit-scrollbar {
    width: 14px;
    height: 18px;
    }
    textarea.area.field.w-input::-webkit-scrollbar-thumb {
    height: 6px;
    border: 4px solid rgba(0, 0, 0, 0);
    background-clip: padding-box;
    -webkit-border-radius: 7px;
    background-color: #6c33da;
    -webkit-box-shadow: inset -1px -1px 0px rgba(0, 0, 0, 0.05), inset 1px 1px 0px rgba(0, 0, 0, 0.05);
    }
    textarea.area.field.w-input::-webkit-scrollbar-button {
    width: 0;
    height: 0;
    display: none;
    }
    textarea.area.field.w-input::-webkit-scrollbar-corner {
    background-color: transparent;
    }
    </style>
    <script type="text/javascript">
    "use strict";!function(){var e=function(){var e,t="__tcfapiLocator",a=[],n=window;for(;n;){try{if(n.frames[t]){e=n;break}}catch(e){}if(n===window.top)break;n=n.parent}e||(!function e(){var a=n.document,r=!!n.frames[t];if(!r)if(a.body){var s=a.createElement("iframe");s.style.cssText="display:none",s.name=t,a.body.appendChild(s)}else setTimeout(e,5);return!r}(),n.__tcfapi=function(){for(var e,t=arguments.length,n=new Array(t),r=0;r<t;r++)n[r]=arguments[r];if(!n.length)return a;if("setGdprApplies"===n[0])n.length>3&&2===parseInt(n[1],10)&&"boolean"==typeof n[3]&&(e=n[3],"function"==typeof n[2]&&n[2]("set",!0));else if("ping"===n[0]){var s={gdprApplies:e,cmpLoaded:!1,cmpStatus:"stub"};"function"==typeof n[2]&&n[2](s)}else a.push(n)},n.addEventListener("message",(function(e){var t="string"==typeof e.data,a={};try{a=t?JSON.parse(e.data):e.data}catch(e){}var n=a.__tcfapiCall;n&&window.__tcfapi(n.command,n.version,(function(a,r){var s={__tcfapiReturn:{returnValue:a,success:r,callId:n.callId}};t&&(s=JSON.stringify(s)),e&&e.source&&e.source.postMessage&&e.source.postMessage(s,"*")}),n.parameter)}),!1))};"undefined"!=typeof module?module.exports=e:e()}();
    </script>