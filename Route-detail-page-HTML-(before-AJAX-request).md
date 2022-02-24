`curl https://www.transmilenio.gov.co/Rutas/servicio_troncal/7_7santa_isabel_portal_suba`:

`var detailUrl =` contains the target detail url.

```html
<!DOCTYPE html>
<html lang="es">
<head prefix="og: http://ogp.me/ns# ">
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<title>BUSCADOR DE RUTAS</title>
<meta name="author" content="TransMilenio" />
<meta name="language" content="spanish" />
<meta property="og:locale" content="es_la" />
<meta property="og:locale:alternate" content="es_es" />
<meta property="og:site_name" content="TransMilenio" />
<meta name="keywords" content="Transmilenio,Transporte,Rutas,Rutas SITP,Rutas Transmilenio,SITP,Integrado,Bogotá,Sistema,Paraderos,Usuarios,Servicios,Usuarios,Estaciones,Seguridad,Costo Pasaje,Buses,Transbordos,Vías,Calles,Troncales" />
<meta name="description" content="Movilizate en Bogotá en TransMilenio, consulta las rutas disponibles y planea tu viaje. Conoce las novedades, mapas, horarios y tarifas." />
<meta property="og:title" content="TransMilenio" />
<meta property="og:description" content="Movilizate en Bogotá en TransMilenio, consulta las rutas disponibles y planea tu viaje. Conoce las novedades, mapas, horarios y tarifas." />
<meta property="og:url" content="www.transmilenio.gov.co" />
<meta property="og:type" content="website" />
<meta name="twitter:title" content="TransMilenio" />
<meta name="twitter:description" content="Movilizate en Bogotá en TransMilenio, consulta las rutas disponibles y planea tu viaje. Conoce las novedades, mapas, horarios y tarifas." />
<meta name="twitter:url" content="www.transmilenio.gov.co" />
<meta name="twitter:card" content="summary_large_image" />
<link href="www.transmilenio.gov.co" rel="canonical" />
<meta name="Robots" content="index,follow" />
<meta name="status" content="www.transmilenio.gov.co" />
<link rel="shortcut icon" href="https://www.transmilenio.gov.co/info/transmilenio/web/portal/img/favicon.png" />
<meta name="google-site-verification" content="g18ZjC21OiIvrEzrbmHfvixbDDBcHLWWNKukFJCp_Rs" /><link href="https://www.transmilenio.gov.co/media/plugins/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet" media="screen" />
<link href="https://www.transmilenio.gov.co/media/plugins/fontawesome/4.6.3/css/font-awesome.min.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/plugins/dataTable/1.10.16/css/dataTables.bootstrap.min.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/plugins/dataTable/1.10.16/ext/Responsive-2.2.1/css/responsive.bootstrap.min.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/plugins/jqueryui/1.12.1/jquery-ui.min.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/plugins/slick/1.6.0/slick.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/plugins/slick/1.6.0/slick-theme.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/plugins/calendar/jquery-timepicker/1.4.4/jquery-ui-timepicker-addon.min.css" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/css/busqueda.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/css/aplicacion.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/css/buscador.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/css/fuentes.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/vendor/prettyPhoto/css/prettyPhoto.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/mod/Bloques/css/bloqueDynamic.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/mod/Bloques/css/animate.min.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/media/css/user.min.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/css/user.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/web/portal/css/user.min.css?nxcache=1603835460" rel="stylesheet" type="text/css" />
<link href="https://www.transmilenio.gov.co/info/transmilenio/web/portal/css/print.min.css" rel="stylesheet" type="text/css" media="print" />
<link href="https://www.transmilenio.gov.co/mod/Bloques/css/bloqueMegamenu.css?nxcache=1603835460" rel="stylesheet" type="text/css" />

<script src="https://www.transmilenio.gov.co/media/plugins/jquery/3.1.0/jquery.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/language/default/language.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/jqueryValidate/1.12.0/dist/jquery.validate.min.js"></script>

</head>
<body class="dModRutas">
<script>
    $("body").addClass("dInternoAmplio")
</script>
<header>
    <div class="container-fluid">
        <div class="row">
            <div class="tabla1 tablaBloque2374 nameEntitie sr-only "
    >
    
    <div class="contenido1">
        <h1>TRANSMILENIO S.A</h1>
    </div>
</div><div class="tabla1 tablaBloque2672  "
    >
    
    <div class="contenido1">
        <nav class="navbar navbar-fixed-left navbar-minimal animate">
    <div class="navbar-toggler animate">
        <span class="menu-icon">Menú rápido</span>
         
    </div>
    <ul class="navbar-menu animate">
        <!-- <li>
            <a href="http://pruebas-transmilenio.nexura.com/#title-actualidad" class="animate">
                <span class="desc animate">Para el viaje</span>
                <span class="glyphicon "></span>
            </a>
        </li>
        <li>
            <a href="http://pruebas-transmilenio.nexura.com/#title-actualidad-dos" class="animate">
                <span class="desc animate">Enalces TM</span>
                <span class="glyphicon "></span>
            </a>
        </li>
        <li>
            <a href="http://pruebas-transmilenio.nexura.com/#ui-id-3" class="animate">
                <span class="desc animate">Noticias de interés</span>
                <span class="glyphicon "></span>
            </a>
        </li>
        <li>
            <a href="http://pruebas-transmilenio.nexura.com/#headingRed1" class="animate">
                <span class="desc animate">Contáctenos</span>
                <span class="glyphicon "></span>
            </a>
        </li>
        <li>
            <a href="http://pruebas-transmilenio.nexura.com/loader.php?lServicio=Rutas&lTipo=busqueda" class="animate">
                <span class="desc animate">Buscador de Rutas</span>
                <span class="glyphicon "></span>
            </a>
        </li> -->
        <li>
            <a href="https://www.transmilenio.gov.co/#sectionviaje" class="animate">
                <span class="desc animate">Para el viaje</span>
                <span class="glyphicon"></span>
            </a>
        </li>
        <li>
            <a href="https://www.transmilenio.gov.co/#sectionenlacestm" class="animate">
                <span class="desc animate">Enalces TM</span>
                <span class="glyphicon"></span>
            </a>
        </li>
        <li>
            <a href="https://www.transmilenio.gov.co/#bloqueTab2Div2569" class="animate">
                <span class="desc animate">Noticias de interés</span>
                <span class="glyphicon"></span>
            </a>
        </li>
        <li>
            <a href="https://www.transmilenio.gov.co/#accordion-red1" class="animate">
                <span class="desc animate">Contáctenos</span>
                <span class="glyphicon"></span>
            </a>
        </li>
        <li>
            <a href="https://www.transmilenio.gov.co/buscador_de_rutas" class="animate">
                <span class="desc animate">Buscador de Rutas</span>
                <span class="glyphicon "></span>
            </a>
        </li>
    </ul>
</nav>


<script>

    $(function () {
        /* START OF DEMO JS - NOT NEEDED */
        if (window.location == window.parent.location) {
            $('#fullscreen').html('<span class="glyphicon glyphicon-resize-small"></span>');
            $('#fullscreen').attr('href', 'http://bootsnipp.com/mouse0270/snippets/PbDb5');
            $('#fullscreen').attr('title', 'Back To Bootsnipp');
        }
        $('#fullscreen').on('click', function (event) {
            event.preventDefault();
            window.parent.location = $('#fullscreen').attr('href');
        });
        $('#fullscreen').tooltip();
        /* END DEMO OF JS */

        $('.navbar-toggler').on('click', function (event) {
            event.preventDefault();
            $(this).closest('.navbar-minimal').toggleClass('open');
        })
    });

    $(document).ready(function () {

        $('.ir-arriba').click(function () {
            $('body, html').animate({
                scrollTop: '0px'
            }, 300);
        });

        $(window).scroll(function () {
            if ($(this).scrollTop() > 0) {
                $('.ir-arriba').slideDown(300);
            } else {
                $('.ir-arriba').slideUp(300);
            }
        });

    });

</script>


<span class="ir-arriba ">&uarr;</span>
    </div>
</div><div class="nxBlock nxBlock2359 nxBlockDesign1 nxBlockConfigTools
 config"
     >
    
    <div class="defaultConfigTools blockContent">
        
            <div class="contentLinkToolsHidden">
            <ul class="linkToolsHidden">
                                                            <li><a title="Ir al contenido principal."
                               href="#inicio"
                               class="linkTools">Ir al contenido principal</a></li>
                                                </ul>
        </div>
    
    <div id="config" class="collapse">
        <div class="container">
            <div class="row">
                <div  class="col-sm-6 col-md-6 contentTools"  >
                    <div class="contentBtnConfigTools">
                        <button type="button" class="btn btn-default btnConfigTools" data-type="configTools"
                                data-typedes="default">Configuraci&oacute;n por defecto</button>
                        <button type="button" class="btn btn-default btnConfigTools" data-type="configTools"
                                data-typedes="highContrast">Alto contraste</button>
                        <button type="button" class="btn btn-default btnConfigTools" data-type="configTools"
                                data-typedes="textOnly">Solo texto</button>
                    </div>

                    <div class="contentIconConfigFont">
                        <a href="#" class="btnConfigTools" title="Habilitar tama&ntilde;o de fuente menor"
                           data-type="configFont" data-typedes="lg">
                            <span class="hide">Tama&ntilde;o de fuente menor</span>
                            <span class="fa fa-font fa-lg" aria-hidden="true"></span>
                        </a>
                        <a href="#" class="btnConfigTools" title="Habilitar tama&ntilde;o de fuente predeterminado"
                           data-type="configFont" data-typedes="2x">
                            <span class="hide">Tama&ntilde;o de fuente predeterminado</span>
                            <span class="fa fa-font fa-2x" aria-hidden="true"></span>
                        </a>
                        <a href="#" class="btnConfigTools" title="Habilitar tama&ntilde;o de fuente menor"
                           data-type="configFont" data-typedes="3x">
                            <span class="hide">Tama&amp;ntildeo de fuente mayor</span>
                            <span class="fa fa-font fa-3x" aria-hidden="true"></span>
                        </a>
                    </div>
                </div>

                                    <div class="col-sm-4 col-md-4 contentConfig">
                        
                                                    <div class="dropdown">
                                <button class="btn btn-default dropdown-toggle" type="button"
                                        data-toggle="dropdown">Idiomas
                                    <span class="caret"></span></button>
                                <ul class="dropdown-menu">
                                                                                                                        <li>
                                                <a href="https://www.transmilenio.gov.co/loader.php?lServicio=Tools2&amp;lTipo=idioma&amp;idioma=es">Espa&ntilde;ol</a>
                                            </li>
                                                                                                                                                                <li>
                                                <a href="https://www.transmilenio.gov.co/loader.php?lServicio=Tools2&amp;lTipo=idioma&amp;idioma=en">Ingl&eacute;s</a>
                                            </li>
                                                                                                            </ul>
                            </div>
                                            </div>
                
            </div>
        </div>
    </div>

            <script>
            function googleTranslateElementInit() {
                new google.translate.TranslateElement({pageLanguage: 'es',autoDisplay: false}, 'google_translate_element');
                window.onunload = function () {
                    killDobleTranslateCookie();
                };

                window.onload = function () {
                    setTimeout(killDobleTranslateCookie, 500);
                }

            }

            function killDobleTranslateCookie() {
                var cookies = document.cookie;
                let cookieGoogtrans = cookies.match(/googtrans=(.*?)(;|$)/g);
                //se valida si hay dos cookies de googtrans
                if (!cookieGoogtrans || cookieGoogtrans.length <= 1)
                    return;
                //se toma la url actual y se valida que no termina en
                //por ejemplo gov.co
                var href = window.location.hostname.split(".");
                if (href.length > 2 && href[0] !== "www") {
                    for (var ref = href; 2 < ref.length;)
                        ref.shift();
                    ref = ref.join(".");
                    if (/([a-z]{3})\.([a-z]{2})$/.test(ref))
                        return;

                    // Se obtiene el valor actual de una de las cookies googtrans
                    let cookieValue = encodeURIComponent(cookieGoogtrans[0].split('=')[1].split(';')[0]);
                    // Se elimina una de las cookies duplicadas
                    document.cookie = "googtrans=; path=/; domain=" + ref + "; expires=Thu, 01 Jan 1970 00:00:01 GMT;";
                    // Se actualiza la cookie con el valor cookieValue y se agrega atributos secure y sameSite
                    document.cookie = "googtrans=" + cookieValue + "; secure; samesite=None";
                }
            }

        </script>
        <script src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
    
    <script>
        function switchConfigTools(typeDesc) {
            var body = $("body");
            body.removeClass("configDefaultTools configHighContrastTools configTextOnlyTools");
            $('[data-type="configTools"]').removeClass("active");

            switch (typeDesc) {
                case 'default':
                    $('[data-typedes="default"]').addClass("active");
                    body.addClass("configDefaultTools");
                    break;
                case 'highContrast':
                    $('[data-typedes="highContrast"]').addClass("active");
                    body.addClass("configHighContrastTools");
                    break;
                case 'textOnly':
                    $('[data-typedes="textOnly"]').addClass("active");
                    body.addClass("configTextOnlyTools");
                    break;
            }
        }

        function switchConfigFont(typeDesc) {
            var body = $("body");
            body.removeClass("faFontLg faFont2x faFont3x");
            $('[data-type="configFont"]').removeClass("active");

            switch (typeDesc) {
                case 'lg':
                    $('[data-typedes="lg"]').addClass("active");
                    body.addClass("faFontLg");
                    break;
                case '2x':
                    $('[data-typedes="2x"]').addClass("active");
                    body.addClass("faFont2x");
                    break;
                case '3x':
                    $('[data-typedes="3x"]').addClass("active");
                    body.addClass("faFont3x");
                    break;
            }
        }

        $(".btnConfigTools").click(function (e) {
            e.preventDefault();
            var type = $(this).data("type");
            var typeDesc = $(this).data("typedes");
            console.log(type + " " + typeDesc);
            document.cookie = type + "=" + typeDesc + "; path=/";

            if (type === "configTools") {
                switchConfigTools(typeDesc);
            }

            if (type === "configFont") {
                switchConfigFont(typeDesc);
            }

        });

        function readCookie(name) {
            var nameEQ = name + "=";
            var ca = document.cookie.split(';');
            for (var i = 0; i < ca.length; i++) {
                var c = ca[i];
                while (c.charAt(0) === ' ') c = c.substring(1, c.length);
                if (c.indexOf(nameEQ) === 0) return c.substring(nameEQ.length, c.length);
            }
            return null;
        }

        $(document).ready(function () {
            var cookieConfigTools = readCookie('configTools');
            var cookieConfigFont = readCookie('configFont');

            if (readCookie('configTools')) {
                switchConfigTools(cookieConfigTools);
            }

            if (readCookie('configFont')) {
                switchConfigFont(cookieConfigFont);
            }
        });
    </script>

    </div>
</div>
<div class="tabla1 tablaBloque2386  "
    >
    
    <div class="contenido1">
        <!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-6724856-1"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag() { dataLayer.push(arguments); }
    gtag('js', new Date());
    gtag('config', 'UA-6724856-1');
</script>

<!-- Google Tag Manager -->
<script>(function (w, d, s, l, i) {
        w[l] = w[l] || []; w[l].push({
            'gtm.start':
                new Date().getTime(), event: 'gtm.js'
        }); var f = d.getElementsByTagName(s)[0],
            j = d.createElement(s), dl = l != 'dataLayer' ? '&l=' + l : ''; j.async = true; j.src =
                'https://www.googletagmanager.com/gtm.js?id=' + i + dl; f.parentNode.insertBefore(j, f);
    })(window, document, 'script', 'dataLayer', 'GTM-5KZT3PV');</script>
<!-- End Google Tag Manager -->

<!-- Google Tag Manager (noscript) -->
<noscript>
    <iframe title="NOscript goggle tag manager" src="https://www.googletagmanager.com/ns.html?id=GTM-5KZT3PV" height="0" width="0"
        style="display:none;visibility:hidden">
    </iframe>
</noscript>
<!-- End Google Tag Manager (noscript) -->
    </div>
</div><div class="tabla1 tablaBloque2338 search "
    >
    
    <div class="contenido1">
        <div id="buscar" class="collapse" >
    <div class="container">
        <form id="buscador-buscar" method="get" action="/buscar/">
            <div class="input-group search-container">
                <label for="search-box" class="sr-only">Buscar</label>
                <input style="color: black !important; " id="search-box" class="form-control search-mod" placeholder="Buscar..." name="q" value=""
                    type="search">
                <span class="input-group-btn">
                    <button class="btn btn-primary search-btn-mod" type="submit">
                        <span class="fa fa-search"></span><span class="hidden">Buscar</span>
                    </button>
                </span>
            </div>
        </form>
    </div>
</div>
    </div>
</div><div class="tabla1 tablaBloque1948 horario container "
    >
            <h2>
                        <span class="nxBlockTitle">Horario de operaci&oacute;n del Sistema TransMilenio:</span>
        </h2>
    
    <div class="contenido1">
        <span style="font-size: 14px;">Lunes-Viernes: 04:00-23:00 Sábado: 04:00-23:00 Domingo-Festivos: 04:00-22:00</span>
    </div>
</div><div class="nxBlock nxBlock2553 nxBlockDesign1 nxBlockLayout
 container encabezado"
     >
    
    <div class="defaultLayout blockContent">
            <div class="layout2553">
        <div class="row">
                            <div class="item col-lg-2 col-md-12 col-sm-12 col-xs-12 ">
                    <div class='bloqueZona1  tipoDisplay'>
            
            <a href="/index.php" title="TransMilenio, el corazón de Bogotá" id='imagendellogo'>
                    <img class="img-responsive " src="https://www.transmilenio.gov.co/info/transmilenio/media/bloque2340.png" id="bloqueImg2340" alt="TransMilenio, el corazón de Bogotá"/>
                </a>
        </div>
                </div>
                            <div class="item pull-right col-lg-6 col-md-12 col-sm-12 col-xs-12 menu-guia">
                    <div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock1966 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces1966">
                            <a class="section fa fa-search" data-toggle="collapse" data-target="#buscar"
                href="#"
                   title="Enlace a Buscador">
                     <strong>Buscador</strong>                 </a>
                                            <a class="section fa fa-universal-access" 
                href="https://www.transmilenio.gov.co/publicaciones/147484/comandos-de-accesibilidad-sitio-web-de-transmilenio/"
                   title="Enlace a Accesibilidad">
                     <strong>Accesibilidad</strong>                 </a>
                                            <a class="section fa fa-sitemap" 
                href="https://www.transmilenio.gov.co/mapa-del-sitio"
                   title="Enlace a Mapa del Sitio">
                     <strong>Mapa del Sitio</strong>                 </a>
                                            <a class="section fa fa-ellipsis-v" data-toggle="collapse" data-target="#opciones"
                href="#"
                   title="Enlace a Opciones">
                     <strong>Opciones</strong>                 </a>
                                            <a class="section fa fa-cog collapse" data-toggle="collapse" data-target="#config"
                href="#"
                   title="Enlace a Configuraci&oacute;n">
                     <strong>Configuraci&oacute;n</strong>                 </a>
                                    </div>
    </div>
</div>
</div>
                </div>
                    </div>
    </div>
    </div>
</div>
<div class="tabla1 tablaBloque2383 container menu-list "
    >
    
    <div class="contenido1">
        <div class="row">
     <div id="opciones" class="collapse">
          <div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2382 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2382">
                            <a class="section " target="_blank"
                href="https://www.outlook.com/transmilenio.gov.co"
                   title="Enlace a Correo">
                     <strong>Correo</strong>                 </a>
                                            <a class="section " target="_blank"
                href="https://transmilenio.sharepoint.com/"
                   title="Enlace a Intranet">
                     <strong>Intranet</strong>                 </a>
                                    </div>
    </div>
</div>
</div>
     </div>
</div>
    </div>
</div><div class="tabla1 tablaBloque2556 menu-movil "
    >
    
    <div class="contenido1">
        <div class="container" style ="margin-bottom: 10px; margin-top: 20px; ">
        <div class="menuPpal">
            <div class='bloqueZona1  tipoDisplay'>
<!--        <div class="row-offcanvas row-offcanvas-right">-->
<nav
    class="navbar navbar-default nxBlock nxBlockMegamenu nxBlockDesign1 nxBlockMegamenu1984 ">
        <div class="navbar-header">
        <button type="button" class="navbar-toggle" data-toggle="collapse"
            data-target=".divNxBlockMegamenu1984">
            <span class="sr-only">Desplegar navegaci&oacute;n</span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
        </button>
    </div>
    <div class="collapse navbar-collapse navbar-ex1-collapse divNxBlockMegamenu1984 row">
                <ul class="nav navbar-nav navbar-right megamenu">
                        <li id="boton1984-1"                >
                <a href='https://www.transmilenio.gov.co/' title='Inicio' >Inicio</a>            </li>
                        <li id="boton1984-2" data-accordion="#accordion"
                class="dropdown dropdown-accordion ">
                <a href="#"                      class="dropdown-toggle" data-toggle="dropdown" aria-expanded="false"
                    title="TRANSMILENIO S.A">
                    TRANSMILENIO S.A                </a>
                                <div class="dropdown-menu">
                                        <div class="row megamenuContenedorGeneral">
                                                                    </div>
                                        <div class="row megamenuContenedorInferior col-md-12">
                        <div rel='enlace'  class='col-md-4' id='accordion2_0'>
<a  class='collapseMenu' data-parent='#accordion2_0' data-toggle='collapse' title='Menu megamenu_family_2subfamily_0' data-object='megamenu_family_2subfamily_0' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Nosotros</strong></a>
 <ul data-objected='megamenu_family_2subfamily_0' class='panel-collapse' id='megamenu_family_2subfamily_0'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Nosotros</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2328 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2328">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146028/historia-de-transmilenio/"
                   title="Enlace a Historia">
                     <strong>Historia</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151101/codigo-de-integridad-de-transmilenio-sa/"
                   title="Enlace a C&oacute;digo de Integridad">
                     <strong>C&oacute;digo de Integridad</strong>                 </a>
                                            <a class="section " target="_blank"
                href="https://www.transmilenio.gov.co/publicaciones/146031/mision-y-vision-de-transmilenio/"
                   title="Enlace a Misi&oacute;n y Visi&oacute;n">
                     <strong>Misi&oacute;n y Visi&oacute;n</strong>                 </a>
                                            <a class="section " target="_blank"
                href="http://negocios.transmilenio.gov.co/loader.php?lServicio=Carrito"
                   title="Enlace a Tienda TShop">
                     <strong>Tienda TShop</strong>                 </a>
                                            <a class="section " target="_blank"
                href="http://negocios.transmilenio.gov.co/index.php"
                   title="Enlace a Portafolio de servicios">
                     <strong>Portafolio de servicios</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152623/perfil-de-alvaro-jose-rengifo-campo-nuevo-gerente-general-de-transmilenio-sa/"
                   title="Enlace a Perfil del Gerente general de TRANSMILENIO S.A.">
                     <strong>Perfil del Gerente general de TRANSMILENIO S.A.</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-4' id='accordion2_1'>
<a  class='collapseMenu' data-parent='#accordion2_1' data-toggle='collapse' title='Menu megamenu_family_2subfamily_1' data-object='megamenu_family_2subfamily_1' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Nuestra entidad</strong></a>
 <ul data-objected='megamenu_family_2subfamily_1' class='panel-collapse' id='megamenu_family_2subfamily_1'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Nuestra entidad</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2329 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2329">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/149009/planes-y-proyectos-institucionales/"
                   title="Enlace a Planes y Proyectos Institucionales">
                     <strong>Planes y Proyectos Institucionales</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151054/sistema-integrado-de-gestion/"
                   title="Enlace a Sistema Integrado de gesti&oacute;n">
                     <strong>Sistema Integrado de gesti&oacute;n</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151027/control-interno/"
                   title="Enlace a Control Interno">
                     <strong>Control Interno</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151028/gestion-ambiental-de-transmilenio/"
                   title="Enlace a Gesti&oacute;n  TransMilenio">
                     <strong>Gesti&oacute;n  TransMilenio</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151029/contratacion-con-transmilenio/"
                   title="Enlace a Contrataci&oacute;n con TransMilenio">
                     <strong>Contrataci&oacute;n con TransMilenio</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151030/informacion-financiera/"
                   title="Enlace a Informaci&oacute;n Financiera">
                     <strong>Informaci&oacute;n Financiera</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151032/normatividad/"
                   title="Enlace a Normatividad">
                     <strong>Normatividad</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152096/notificaciones-disciplinarias-de-transmilenio-sa/"
                   title="Enlace a Notificaciones Disciplinarias">
                     <strong>Notificaciones Disciplinarias</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-4' id='accordion2_2'>
<a  class='collapseMenu' data-parent='#accordion2_2' data-toggle='collapse' title='Menu megamenu_family_2subfamily_2' data-object='megamenu_family_2subfamily_2' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>De tu Interés</strong></a>
 <ul data-objected='megamenu_family_2subfamily_2' class='panel-collapse' id='megamenu_family_2subfamily_2'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >De tu Interés</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2432 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2432">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151028/gestion-ambiental-de-transmilenio/"
                   title="Enlace a Gesti&oacute;n Ambiental de TransMilenio">
                     <strong>Gesti&oacute;n Ambiental de TransMilenio</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/149180/estadisticas-de-oferta-y-demanda-del-sistema-integrado-de-transporte-publico-sitp/"
                   title="Enlace a TransMilenio en Cifras">
                     <strong>TransMilenio en Cifras</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151197/todo-acerca-de-la-adjudicacion-de-la-nueva-flota-de-transmilenio/"
                   title="Enlace a Adjudicaci&oacute;n Nueva flota">
                     <strong>Adjudicaci&oacute;n Nueva flota</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151278/rendicion-de-cuentas-2019-de-transmilenio/"
                   title="Enlace a Rendici&oacute;n de cuentas 2019 de TransMilenio">
                     <strong>Rendici&oacute;n de cuentas 2019 de TransMilenio</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151450/resultados-de-linea-base-en-cifras-de-colados-en-transmilenio/"
                   title="Enlace a L&iacute;nea base de Evasi&oacute;n Troncal">
                     <strong>L&iacute;nea base de Evasi&oacute;n Troncal</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152272/otrosies-estructurales-contratos-de-concesion-de-fase-iii/"
                   title="Enlace a Otros&iacute;es estructurales">
                     <strong>Otros&iacute;es estructurales</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div>                    </div>
                                    </div>
                            </li>
                        <li id="boton1984-3" data-accordion="#accordion"
                class="dropdown dropdown-accordion ">
                <a href="#"                      class="dropdown-toggle" data-toggle="dropdown" aria-expanded="false"
                    title="Viaje en TransMi">
                    Viaje en TransMi                </a>
                                <div class="dropdown-menu">
                                        <div class="row megamenuContenedorGeneral">
                                                                    </div>
                                        <div class="row megamenuContenedorInferior col-md-12">
                        <div rel='enlace'  class='col-md-4' id='accordion3_0'>
<a  class='collapseMenu' data-parent='#accordion3_0' data-toggle='collapse' title='Menu megamenu_family_3subfamily_0' data-object='megamenu_family_3subfamily_0' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Medios de Pago</strong></a>
 <ul data-objected='megamenu_family_3subfamily_0' class='panel-collapse' id='megamenu_family_3subfamily_0'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Medios de Pago</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2330 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2330">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146168/medio-de-pago-de-transmilenio/"
                   title="Enlace a Tipos de tarjetas">
                     <strong>Tipos de tarjetas</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146280/tarifas/"
                   title="Enlace a Tarifas">
                     <strong>Tarifas</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151512/paso-a-paso-para-recargar-por-internet-la-tarjeta-personalizada-tullave/"
                   title="Enlace a Paso a paso para recargar por internet la tarjeta personalizada">
                     <strong>Paso a paso para recargar por internet la tarjeta personalizada</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152182/como-recargar-la-tarjeta-tullave-desde-el-celular/"
                   title="Enlace a Recarga digital Tullave">
                     <strong>Recarga digital Tullave</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-4' id='accordion3_1'>
<a  class='collapseMenu' data-parent='#accordion3_1' data-toggle='collapse' title='Menu megamenu_family_3subfamily_1' data-object='megamenu_family_3subfamily_1' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Cómo utilizar TransMi</strong></a>
 <ul data-objected='megamenu_family_3subfamily_1' class='panel-collapse' id='megamenu_family_3subfamily_1'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Cómo utilizar TransMi</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2331 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2331">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152651/informacion-de-interes-de-transmilenio-sa/"
                   title="Enlace a Informaci&oacute;n inter&eacute;s de TRANSMILENIO S.A.">
                     <strong>Informaci&oacute;n inter&eacute;s de TRANSMILENIO S.A.</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151634/planea-el-viaje-con-transmi-app/"
                   title="Enlace a Planea tu viaje con TransMi App">
                     <strong>Planea tu viaje con TransMi App</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151051/buses-de-transmilenio/"
                   title="Enlace a Buses de TransMilenio">
                     <strong>Buses de TransMilenio</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146180/infraestructura/"
                   title="Enlace a Infraestructura">
                     <strong>Infraestructura</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146188/operacion/"
                   title="Enlace a Operaci&oacute;n">
                     <strong>Operaci&oacute;n</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/147584/cicloparqueaderos-en-el-sistema-transmilenio/"
                   title="Enlace a Cicloparqueaderos">
                     <strong>Cicloparqueaderos</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/149132/manual-del-usuario/"
                   title="Enlace a Manual del Usuario">
                     <strong>Manual del Usuario</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-4' id='accordion3_2'>
<a  class='collapseMenu' data-parent='#accordion3_2' data-toggle='collapse' title='Menu megamenu_family_3subfamily_2' data-object='megamenu_family_3subfamily_2' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>TuLlave</strong></a>
 <ul data-objected='megamenu_family_3subfamily_2' class='panel-collapse' id='megamenu_family_3subfamily_2'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >TuLlave</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2332 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2332">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151042/que-es-la-tarjeta-tullave/"
                   title="Enlace a &iquest;Qu&eacute; es la Tarjeta TuLlave?">
                     <strong>&iquest;Qu&eacute; es la Tarjeta TuLlave?</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151048/puntos-de-atencion-tullave/"
                   title="Enlace a Puntos de recarga">
                     <strong>Puntos de recarga</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div>                    </div>
                                    </div>
                            </li>
                        <li id="boton1984-4"                >
                <a href='https://www.transmilenio.gov.co/TransMiCable/' title='TransMiCable' >TransMiCable</a>            </li>
                        <li id="boton1984-5"                >
                <a href='https://transmichiquis.transmilenio.gov.co/' title='TransMiChiquis' target="blank">TransMiChiquis</a>            </li>
                        <li id="boton1984-6" data-accordion="#accordion"
                class="dropdown dropdown-accordion ">
                <a href="#"                      class="dropdown-toggle" data-toggle="dropdown" aria-expanded="false"
                    title="Noticias">
                    Noticias                </a>
                                <div class="dropdown-menu">
                                        <div class="row megamenuContenedorGeneral">
                                                                    </div>
                                        <div class="row megamenuContenedorInferior col-md-12">
                        <div rel='enlace'  class='col-md-12' id='accordion6_0'>
<a  class='collapseMenu' data-parent='#accordion6_0' data-toggle='collapse' title='Menu megamenu_family_6subfamily_0' data-object='megamenu_family_6subfamily_0' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Noticias de TransMilenio</strong></a>
 <ul data-objected='megamenu_family_6subfamily_0' class='panel-collapse' id='megamenu_family_6subfamily_0'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Noticias de TransMilenio</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2334 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2334">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/noticias/?tema=9"
                   title="Enlace a Comunicados Oficiales">
                     <strong>Comunicados Oficiales</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/noticias/?tema=10"
                   title="Enlace a Boletines Informativos">
                     <strong>Boletines Informativos</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/noticias/?tema=11"
                   title="Enlace a TransMi al Dia">
                     <strong>TransMi al Dia</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/noticias/?tema=18"
                   title="Enlace a Especiales">
                     <strong>Especiales</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div>                    </div>
                                    </div>
                            </li>
                        <li id="boton1984-7"                >
                <a href='https://www.transmilenio.gov.co/publicaciones/149055/transparencia-y-acceso-a-la-informacion-publica-transmilenio/' title='Transparencia' >Transparencia</a>            </li>
                        <li id="boton1984-8" data-accordion="#accordion"
                class="dropdown dropdown-accordion ">
                <a href="#"                      class="dropdown-toggle" data-toggle="dropdown" aria-expanded="false"
                    title="Atención Ciudadana">
                    Atención Ciudadana                </a>
                                <div class="dropdown-menu">
                                        <div class="row megamenuContenedorGeneral">
                                                                    </div>
                                        <div class="row megamenuContenedorInferior col-md-12">
                        <div rel='enlace'  class='col-md-4' id='accordion8_0'>
<a  class='collapseMenu' data-parent='#accordion8_0' data-toggle='collapse' title='Menu megamenu_family_8subfamily_0' data-object='megamenu_family_8subfamily_0' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Canales de atención al usuario</strong></a>
 <ul data-objected='megamenu_family_8subfamily_0' class='panel-collapse' id='megamenu_family_8subfamily_0'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Canales de atención al usuario</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2335 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2335">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/151005/atencion-ciudadana/"
                   title="Enlace a Lineas de atenci&oacute;n al usuario">
                     <strong>Lineas de atenci&oacute;n al usuario</strong>                 </a>
                                            <a class="section " 
                href="http://www.bogota.gov.co/sdqs"
                   title="Enlace a Bogot&aacute; te Escucha">
                     <strong>Bogot&aacute; te Escucha</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-4' id='accordion8_1'>
<a  class='collapseMenu' data-parent='#accordion8_1' data-toggle='collapse' title='Menu megamenu_family_8subfamily_1' data-object='megamenu_family_8subfamily_1' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Peticiones, quejas, reclamos</strong></a>
 <ul data-objected='megamenu_family_8subfamily_1' class='panel-collapse' id='megamenu_family_8subfamily_1'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Peticiones, quejas, reclamos</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2336 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2336">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/147212/como-presentar-una-pqrs/"
                   title="Enlace a C&oacute;mo hace una PQRS">
                     <strong>C&oacute;mo hace una PQRS</strong>                 </a>
                                            <a class="section " 
                href="http://www.bogota.gov.co/sdqs/consultar-peticion"
                   title="Enlace a Estado de mi PQRS">
                     <strong>Estado de mi PQRS</strong>                 </a>
                                            <a class="section " target="blank"
                href="https://www.transmilenio.gov.co/formularios/63"
                   title="Enlace a Encuesta para los usuarios">
                     <strong>Encuesta para los usuarios</strong>                 </a>
                                            <a class="section " target="blank"
                href="https://www.transmilenio.gov.co/publicaciones/151340/como-solicitar-grabaciones-de-las-camaras-dentro-del-sistema-transmilenio/"
                   title="Enlace a &iquest;C&oacute;mo solicitar grabaciones de las c&aacute;maras dentro del Sistema TransMilenio?">
                     <strong>&iquest;C&oacute;mo solicitar grabaciones de las c&aacute;maras dentro del Sistema TransMilenio?</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152259/que-debo-hacer-en-caso-de-perder-documentos-en-transmilenio/"
                   title="Enlace a &iquest;Qu&eacute; debo hacer en caso de perder documentos en TransMilenio?">
                     <strong>&iquest;Qu&eacute; debo hacer en caso de perder documentos en TransMilenio?</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-2' id='accordion8_2'>
<a  class='collapseMenu' data-parent='#accordion8_2' data-toggle='collapse' title='Menu megamenu_family_8subfamily_2' data-object='megamenu_family_8subfamily_2' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Defensor del Ciudadano de TRANSMILENIO</strong></a>
 <ul data-objected='megamenu_family_8subfamily_2' class='panel-collapse' id='megamenu_family_8subfamily_2'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Defensor del Ciudadano de TRANSMILENIO</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2337 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2337">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146297/defensoria-del-usuario-de-transmilenio/"
                   title="Enlace a Qui&eacute;nes somos">
                     <strong>Qui&eacute;nes somos</strong>                 </a>
                                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/146300/cuando-acudir/"
                   title="Enlace a C&oacute;mo acudir">
                     <strong>C&oacute;mo acudir</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-2' id='accordion8_3'>
<a  class='collapseMenu' data-parent='#accordion8_3' data-toggle='collapse' title='Menu megamenu_family_8subfamily_3' data-object='megamenu_family_8subfamily_3' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Gestión Social</strong></a>
 <ul data-objected='megamenu_family_8subfamily_3' class='panel-collapse' id='megamenu_family_8subfamily_3'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Gestión Social</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2431 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2431">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/147217/que-es-gestion-social/"
                   title="Enlace a Qui&eacute;nes somos">
                     <strong>Qui&eacute;nes somos</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div><div rel='enlace'  class='col-md-4' id='accordion8_4'>
<a  class='collapseMenu' data-parent='#accordion8_4' data-toggle='collapse' title='Menu megamenu_family_8subfamily_4' data-object='megamenu_family_8subfamily_4' data-url='#'  href='#' >
<span class='fa fa-chevron-right pull-right visible-xs'></span><strong>Responsabilidad Social</strong></a>
 <ul data-objected='megamenu_family_8subfamily_4' class='panel-collapse' id='megamenu_family_8subfamily_4'>

<li>
<a class="megamenuPublicacionesEnlace visible-xs" data-href="#" >Responsabilidad Social</a>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2666 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2666">
                            <a class="section " 
                href="https://www.transmilenio.gov.co/publicaciones/152461/acciones-de-responsabilidad-social-de-transmilenio/"
                   title="Enlace a Acciones">
                     <strong>Acciones</strong>                 </a>
                                    </div>
    </div>
</div>
</div> 
</li>
</ul>
</div>                    </div>
                                    </div>
                            </li>
                    </ul>
    </div>

    <script>
    $(document).ready(function() {
        var estadoMenu = 0;
        $(".dropdown").click(function() {
            if ($(window).width() < 769 && estadoMenu == 0) {
                estadoMenu = 1;
                $(".collapseMenu").each(function() {
                    //                                $(this).addClass('fa fa-chevron-right');
                    var listado = $(this).data('object');
                    $("#" + listado).addClass('collapse');
                    $(this).attr("href", "#" + listado);
                });
                $(".megamenuPublicacionesEnlace").each(function() {
                    var valorHref = $(this).data("href");
                    $(this).prop("href", valorHref);
                });
                $('html, body').animate({
                    scrollTop: $("#" + $(this).attr("id")).offset().top
                });
            } else if ($(window).width() < 769) {
                $('html, body').animate({
                    scrollTop: $("#" + $(this).attr("id")).offset().top
                });
            } else if ($(window).width() > 769 && estadoMenu == 1) {
                estadoMenu = 0;
                $(".megamenuPublicacionesEnlace").each(function() {
                    var valorHref = $(this).data("href");
                    $(this).attr("href", "#");
                });
                $(".collapseMenu").each(function() {
                    $(this).removeClass('fa fa-chevron-right');
                    var listado = $(this).data('object');
                    $("#" + listado).removeClass('collapse');
                    $(this).attr("href", $(this).data("url"));
                });

            }
        });

        $('.dropdown-accordion').on('show.bs.dropdown', function(event) {
            var accordion = $(this).find($(this).data('accordion'));
            accordion.find('.panel-collapse.in').collapse('hide');
        }).on('click', 'a[data-toggle="collapse"]', function(event) {
            event.preventDefault();
            event.stopPropagation();
            $($(this).data('parent')).find('.panel-collapse.in').collapse('hide');
            $($(this).attr('href')).collapse('show');
        });

            }); // ready
    </script>
    </nav>
<!--        </div>-->
</div>
        </div>
        </div>
    </div>
</div><div class="tabla1 tablaBloque2584 container lavar-manos-text "
    >
    
    <div class="contenido1">
        <div class="container">
    <div class="row align-items-start" style="margin-top: 20px;">
        <div class="col-xs-12 col-md-6">
           <div class='bloqueZona1  tipoDisplay'><div class="tabla1 tablaBloque2558 slider-lavamanos "
    >
    
    <div class="contenido1">
        <div style="text-align: center;">
<h3>Proceso de desinfección y lavado de estaciones</h3>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2559 nxBlockDesign1 nxBlockDynamic
 nxBlockDynamicLayout8 "
     >
    
    <div class="defaultDynamic blockContent">
            <div class="slider2559 nxBlockDynamic">
                    <div class="item ">
                                    <a href="#"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Zona 1">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Zona 1</p>
                        </div>
                    </a>
                                        <a href="#"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="Portal Dorado 7:00 a.m. a 9:00 a.m.">
                        <div class="text-info">
                            <p class="descriptionPosition">Portal Dorado 7:00 a.m. a 9:00 a.m.</p>
                        </div>
                    </a>
                                                            <a href="#"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="#"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Zona 2">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Zona 2</p>
                        </div>
                    </a>
                                        <a href="#"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="Avenida el Dorado 9:45 a.m. a 10:30 a.m.">
                        <div class="text-info">
                            <p class="descriptionPosition">Avenida el Dorado 9:45 a.m. a 10:30 a.m.</p>
                        </div>
                    </a>
                                                            <a href="#"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="#"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Zona 3">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Zona 3</p>
                        </div>
                    </a>
                                        <a href="#"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="Universidad Nacional 11:00 a.m. a 11:45 a.m.">
                        <div class="text-info">
                            <p class="descriptionPosition">Universidad Nacional 11:00 a.m. a 11:45 a.m.</p>
                        </div>
                    </a>
                                                            <a href="#"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="#"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Zona 4">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Zona 4</p>
                        </div>
                    </a>
                                        <a href="#"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="Camp&iacute;n 12:15 m. a 1:00 p.m.">
                        <div class="text-info">
                            <p class="descriptionPosition">Camp&iacute;n 12:15 m. a 1:00 p.m.</p>
                        </div>
                    </a>
                                                            <a href="#"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="#"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Zona 5">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Zona 5</p>
                        </div>
                    </a>
                                        <a href="#"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="Movistar Arena 1:30 p.m. a 2:15 p.m.">
                        <div class="text-info">
                            <p class="descriptionPosition">Movistar Arena 1:30 p.m. a 2:15 p.m.</p>
                        </div>
                    </a>
                                                            <a href="#"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
            </div>

    
    <script>$(document).ready(function(){$(".slider2559").slick({accessibility:false,fade:false,respondTo:"window",prevArrow:"<button type='button' class='slick-prev' title='Anterior'><span class='sr-only'>Anterior</span></button>",nextArrow:"<button type='button' class='slick-next' title='Siguiente'><span class='sr-only'>Siguiente</span></button>",lazyLoad:"ondemand",slidesToShow:1,slidesToScroll:1,arrows:true,dots:true,autoplay:false,autoplaySpeed:5000,vertical:true,dotsClass:"dotsDynamic",responsive:[{"breakpoint":768,"settings":{"rows":1,"slidesToScroll":1,"slidesToShow":2,"slidesPerRow":2,"swipeToSlide":true,"dotsClass":"slick-dots"}},{"breakpoint":480,"settings":{"arrows":false,"rows":1,"slidesToScroll":1,"slidesToShow":1,"slidesPerRow":1,"swipeToSlide":true,"dotsClass":"slick-dots"}}]}).slickAnimation();$(".playslider2559").on("click", function(){var $pauseBtn = $(this);if ($pauseBtn.hasClass("fa-play")){$(".slider2559").slick("slickPlay");$pauseBtn.removeClass("fa-play");$pauseBtn.addClass("fa-pause");} else {$(".slider2559").slick("slickPause");$pauseBtn.removeClass("fa-pause");$pauseBtn.addClass("fa-play");}});});</script>

    </div>
</div>
</div>
</div>
    </div>
</div></div>
        </div>

        <div class="col-xs-12 col-md-6">
            <div class='bloqueZona1  tipoDisplay'><div class="tabla1 tablaBloque2516 slider-lavamanos "
    >
    
    <div class="contenido1">
        <div style="text-align: center;">
<h3>Nuevas Rutas</h3>
<div class='bloqueZona1  tipoDisplay'><div class="nxBlock nxBlock2515 nxBlockDesign1 nxBlockDynamic
 nxBlockDynamicLayout8 "
     >
    
    <div class="defaultDynamic blockContent">
            <div class="slider2515 nxBlockDynamic">
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/K810_K810fontibn_brisas"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 1">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 1</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/K810_K810fontibn_brisas"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="K810 Fontib&oacute;n Brisas">
                        <div class="text-info">
                            <p class="descriptionPosition">K810 Fontib&oacute;n Brisas</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/K810_K810fontibn_brisas"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/L810_L810Gaviotas"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 2">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 2</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/L810_L810Gaviotas"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="L810 Gaviotas">
                        <div class="text-info">
                            <p class="descriptionPosition">L810 Gaviotas</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/L810_L810Gaviotas"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/H627_H627Alpes"
                       target='_blank' data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 3">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 3</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/H627_H627Alpes"
                       target='_blank' data-anim-hover=""
                       class="description   linkDescription"
                       title="H627 Alpes">
                        <div class="text-info">
                            <p class="descriptionPosition">H627 Alpes</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/H627_H627Alpes"
                           target='_blank' data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/D627_D627santa_helenita"
                       target ="_blank" data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 4">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 4</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/D627_D627santa_helenita"
                       target ="_blank" data-anim-hover=""
                       class="description   linkDescription"
                       title="D627 Santa Helenita">
                        <div class="text-info">
                            <p class="descriptionPosition">D627 Santa Helenita</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/D627_D627santa_helenita"
                           target ="_blank" data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/C156_C156Bilbao"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 5">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 5</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/C156_C156Bilbao"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="C156 Bilbao">
                        <div class="text-info">
                            <p class="descriptionPosition">C156 Bilbao</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/C156_C156Bilbao"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/G156_G156el_recreo"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 6">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 6</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/G156_G156el_recreo"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="G156 El Recreo">
                        <div class="text-info">
                            <p class="descriptionPosition">G156 El Recreo</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/G156_G156el_recreo"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/K311_K311puente_grande"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 7">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 7</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/K311_K311puente_grande"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="K311 Puente Grande">
                        <div class="text-info">
                            <p class="descriptionPosition">K311 Puente Grande</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/K311_K311puente_grande"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
                    <div class="item ">
                                    <a href="https://www.transmilenio.gov.co/Rutas/urbanas/G311_G311bosa_san_jos"
                        data-anim-hover=""
                       class="title   linkTitle"
                       title="Ruta 8">
                        <div class="text-info">
                            <p class="titlePosition  hide ">Ruta 8</p>
                        </div>
                    </a>
                                        <a href="https://www.transmilenio.gov.co/Rutas/urbanas/G311_G311bosa_san_jos"
                        data-anim-hover=""
                       class="description   linkDescription"
                       title="G311 Bosa San Jos&eacute;">
                        <div class="text-info">
                            <p class="descriptionPosition">G311 Bosa San Jos&eacute;</p>
                        </div>
                    </a>
                                                            <a href="https://www.transmilenio.gov.co/Rutas/urbanas/G311_G311bosa_san_jos"
                            data-anim-hover=""
                           class="date   inFocusdes linkDate"
                           title="date">
                            <div class="datePosition ">
                                <p class="day">31</p>
                                <p class="month">Dic</p>
                            </div>
                        </a>
                                                </div>
            </div>

    
    <script>$(document).ready(function(){$(".slider2515").slick({accessibility:false,fade:false,respondTo:"window",prevArrow:"<button type='button' class='slick-prev' title='Anterior'><span class='sr-only'>Anterior</span></button>",nextArrow:"<button type='button' class='slick-next' title='Siguiente'><span class='sr-only'>Siguiente</span></button>",lazyLoad:"ondemand",slidesToShow:1,slidesToScroll:1,arrows:true,dots:true,autoplay:false,autoplaySpeed:5000,vertical:true,dotsClass:"dotsDynamic",responsive:[{"breakpoint":768,"settings":{"rows":1,"slidesToScroll":1,"slidesToShow":2,"slidesPerRow":2,"swipeToSlide":true,"dotsClass":"slick-dots"}},{"breakpoint":480,"settings":{"arrows":false,"rows":1,"slidesToScroll":1,"slidesToShow":1,"slidesPerRow":1,"swipeToSlide":true,"dotsClass":"slick-dots"}}]}).slickAnimation();$(".playslider2515").on("click", function(){var $pauseBtn = $(this);if ($pauseBtn.hasClass("fa-play")){$(".slider2515").slick("slickPlay");$pauseBtn.removeClass("fa-play");$pauseBtn.addClass("fa-pause");} else {$(".slider2515").slick("slickPause");$pauseBtn.removeClass("fa-pause");$pauseBtn.addClass("fa-play");}});});</script>

    </div>
</div>
</div>
</div>
    </div>
</div></div>
        </div>
    </div>
</div>
    </div>
</div><div class="nxBlock nxBlock2360 nxBlockDesign1 nxBlockEnlaces typeList btn-newsletter">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2360">
                            <a class="section icon-boletin" 
                href="https://www.transmilenio.gov.co/loader.php?lServicio=Newsletter"
                   title="Enlace a Recibe noticias de TransMilenio">
                     <strong>Recibe noticias de TransMilenio</strong>                 </a>
                                    </div>
    </div>
</div>
<div class="tabla1 tablaBloque2653 menu-movil "
    >
    
    <div class="contenido1">
        
    </div>
</div><div class="tabla1 tablaBloque2670  "
    >
    
    <div class="contenido1">
        
    </div>
</div>
        </div>
    </div>
</header>

<div id="main-content">
    <div class="container main-content">
        <div id="infoPrincipal">
    <ul class="modPath breadcrumb">
            <li class="modPath-home"><a href="https://www.transmilenio.gov.co/"><span class="fa fa-home"></span><span class="text">Inicio</span></a></li>
    
    
    <li>BUSCADOR DE RUTAS</li>
</ul>


    <h1>BUSCADOR DE RUTAS</h1>

    <div class="modMenuContainer row"></div>
    <div class="modContent">
        
        
    <!-- Nav tabs -->
    <ul class="nav nav-tabs" role="tablist">
        <li role="presentation" class="tipoPlanearViaje hide" id="tipoPlanearViaje">
            <a href="#planearViaje" aria-controls="planearViaje" role="tab" data-toggle="tab">PLANEAR VIAJE</a>
        </li>

        <li role="presentation" class="tipoServicioTab active tabSel" id="tipoServicioTab">
            <a href="#encontrarRuta" aria-controls="encontrarRuta" role="tab" data-toggle="tab">ENCONTRAR RUTA</a>
        </li>

        <li role="presentation" class="puntoParadaTab " id="puntoParadaTab">
            <a href="#paraderos" aria-controls="paraderos" role="tab" data-toggle="tab">PARADEROS</a>
        </li>
    </ul>

    <!-- Tab panes -->
    <div class="tab-content">
        <div role="tabpanel" class="tab-pane hide" id="planearViaje"><div class="col-md-4 zonaFiltro">


    <form id="frmPlaneaRuta" method="POST" action="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=consultarCache">
        <fieldset class="fieldSetPlanea">
            <h3 class="title-tab">Planear viaje  <span>(versi&oacute;n de prueba)</span></h3>
            <p>Ingrese su origen o ubicaci&oacute;n, posteriormente, su destino. Tambi&eacute;n puede usar el mapa para definir el origen (punto A) y destino (punto B) (de clic en el mapa).</p>

            <div class="form-group">
                <label for="txtOrigen2">Origen:</label><br>
                <input type="text" id="txtOrigen2" name="txtOrigen2"
                       title="Origen:" class="txtOrigen2 form-control"
                       value=""/>
                <p class="ignoreAaa"
                   style="color: #8e8585; font-style: italic; padding: 2px;">Ejemplo: Aeropuerto El Dorado</p>
            </div>

            <div class="form-group">
                <label for="txtOrigen" class="hide">Coordenada Origen</label><br>
                <input type="text" id="txtOrigen" title="Coordenada" name="txtOrigen" class="txtOrigen form-control"
                       value="" readonly=""/>
            </div>

            <div class="wp-opciones"><a class="cambiarOpciones"><span class="fa fa-refresh"
                                                                      title="Intercambiar origen y destino"></span></a>
            </div>


            <div class="form-group">
                <label for="txtDestino2">Destino:</label><br>
                <input type="text" id="txtDestino2" name="txtDestino2"
                       title="Destino:" class="txtDestino2 form-control"
                       value=""/>
            </div>

            <div class="form-group">
                <label for="txtDestino" class="hide">Coordenada Destino</label><br>
                <input type="text" id="txtDestino" name="txtDestino" title="Coordenada" class="txtDestino form-control"
                       value="" readonly=""/>
            </div>

            <a class="btn_restablecer" id="btn_restablecer">Restablecer</a><br>
            <div class="planear-action">
                <input id="btn_planear" class="btn btn-primary" type="submit"
                       value="Planear">
                <input name='sxToken' type='hidden' value='f9cfb35fe32d6e30f8240d24cf6a953c'>
            </div>

        </fieldset>

    </form>

</div>

<div class="col-md-8 " id="mapaPlanearViaje">
    <ul class="modPath breadcrumb" id="ocult">
        <li class="modPath-home">Usted est&aacute; en: <a href="/"
                                                          title="Inicio">Inicio</a></li>
        <li><a href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda"
               title="Buscador de rutas">Buscador de rutas</a>
        </li>
        <li title="Planear viaje  <span>(versi&oacute;n de prueba)</span>">Planear viaje  <span>(versi&oacute;n de prueba)</span></li>
    </ul>
    <p class="noticiaDestacada"><span>&#xA1;Importante!</span> El planeador de  viaje de TRANSMILENIO S.A. se encuentra en una versi&#xF3;n de prueba (Beta), este producto ser&#xE1; insumo para inspeccionar funcionalidades, navegabilidad y estabilidad en el  servicio de planear su viaje. Agradecemos su comprensi&#xF3;n durante el tiempo en que el planeador se encuentre en prueba.</p>
    <div id="map" style="width:100%;height:500px"></div>
    <div id="directionsPanel" style="width:100%;height: auto"></div>

        <script defer
            src="https://maps.googleapis.com/maps/api/js?key=AIzaSyA3k3pOaAnYdf1SFxZhZup50oXtMx5rRMc&libraries=places&callback=myMap&language=es"></script>
    <br>
    <div class="enlaceBoton">
        <a href="publicaciones.php?id=90082" target="_blank" title="D&eacute;jenos su opini&oacute;n.">D&eacute;jenos
            su opini&oacute;n</a>
    </div>
</div>

<div id="resultadoPlanearViaje" class="col-md-8" style="display: none"></div>

<div id="sugerenciaPlanearViaje" class="col-md-8" style="display: none"></div>
</div>
        <div role="tabpanel" class="tab-pane active" id="encontrarRuta"><div class="col-md-4 zonaFiltro">

    <div id="search_ruta">
        <form id="form_search_ruta" name="form_search_ruta" method="POST" action="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=findRutas">
            <h3>Encuentra tu ruta:</h3>

            <div class="form-group">
                <label for="valueRuta"
                       style="margin: 0 0 9px !important;width: 100%;">Nombre de ruta</label>
                <p class="ignoreAaa">Ejemplo: 18-13 o Lomitas y Capilla</p>
                <input class="form-control" type="text" maxlength="250" name="valueRuta" id="valueRuta"
                       title="Ingresar el n&uacute;mero o nombre de la ruta. Ejemplo: 18-13 o Lomitas y Capilla" required>
            </div>
            
            <div class="form-group text-right">
                <a href="#" id="btnResetFormSearch">Restablecer</a>
                <script>
                    $(function(){
                       $("#btnResetFormSearch").on('click', function(e){
                           e.preventDefault();
                           $("#valueRuta").val('');
                       });
                    });
                </script>

            </div>

            <div class="form-group">
                <input id="busquedaBtn" class="btn" type="submit" value="Buscar"><br>
            </div>
            <a id="busqueda_avanzada" title="B&uacute;squeda avanzada. Presione enter para desplegar los tipos de servicios">Filtrar tipo de bus</a>

            <input name='sxToken' type='hidden' value='2ade26055dda3ff59f42ee5622044bf5'>
        </form>
    </div>

    <div id="filtroRutas" class="tabla1 filtroRutas" style="display: none">
        <h3>Tipo de servicio:</h3>
        <p>Escoge el tipo de servicio para realizar tu viaje.</p>
        <form class="formGen" method="POST" id="formFilter">
            <fieldset>
                <legend class="hide">Escoge el tipo de servicio para realizar tu viaje.</legend>
                <ul class="listaTipoRutas" id="listaTipoRutas">
                                        <li class="itemTipoRuta">
                        <a title="Presione la tecla enter para selecionar Troncales, Despu&eacute;s de selecionar Troncales presione la tecla F para ir al filtro."
                           class="tipoRuta clicTipoRuta "
                           id="tipoRuta-6" data-value="6"
                           href="#">Troncales</a>
                    </li>
                                        <li class="itemTipoRuta">
                        <a title="Presione la tecla enter para selecionar Alimentadoras, Despu&eacute;s de selecionar Alimentadoras presione la tecla F para ir al filtro."
                           class="tipoRuta clicTipoRuta "
                           id="tipoRuta-7" data-value="7"
                           href="#">Alimentadoras</a>
                    </li>
                                        <li class="itemTipoRuta">
                        <a title="Presione la tecla enter para selecionar Urbanas, Despu&eacute;s de selecionar Urbanas presione la tecla F para ir al filtro."
                           class="tipoRuta clicTipoRuta "
                           id="tipoRuta-8" data-value="8"
                           href="#">Urbanas</a>
                    </li>
                                        <li class="itemTipoRuta">
                        <a title="Presione la tecla enter para selecionar Complementarias, Despu&eacute;s de selecionar Complementarias presione la tecla F para ir al filtro."
                           class="tipoRuta clicTipoRuta "
                           id="tipoRuta-9" data-value="9"
                           href="#">Complementarias</a>
                    </li>
                                        <li class="itemTipoRuta">
                        <a title="Presione la tecla enter para selecionar Especiales, Despu&eacute;s de selecionar Especiales presione la tecla F para ir al filtro."
                           class="tipoRuta clicTipoRuta "
                           id="tipoRuta-10" data-value="10"
                           href="#">Especiales</a>
                    </li>
                                    </ul>
            </fieldset>
            <div id="containerFieldsFilter" class="containerFieldsFilter"
                 data-url="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=sesionFiltro">
                            </div>
            <input id="buscaRuta" class="buscaRuta hide" type="submit" name="submit" title="Buscar Ruta"
                   value="Buscar Ruta"/>
        </form>
    </div>

    <div>
        <p>
            <a target="_blank" href="https://www.transmilenio.gov.co/publicaciones/150402/publicacionesmapa_interactivo_de_transmilenio/" class="btn btn-red">Mapa interactivo TMSA</a>
        </p>
        <p>
            <a target="_blank" href="https://www.transmilenio.gov.co/plano_de_estaciones_y_portales_de_transmilenio" class="btn btn-red">Planos de estaci&oacute;n</a>
        </p>
    </div>
</div>

<div class="col-md-8" id="resultadoBusqueda">
    <div class='sk-circle'>
        <div class='sk-circle1 sk-child'></div>
        <div class='sk-circle2 sk-child'></div>
        <div class='sk-circle3 sk-child'></div>
        <div class='sk-circle4 sk-child'></div>
        <div class='sk-circle5 sk-child'></div>
        <div class='sk-circle6 sk-child'></div>
        <div class='sk-circle7 sk-child'></div>
        <div class='sk-circle8 sk-child'></div>
        <div class='sk-circle9 sk-child'></div>
        <div class='sk-circle10 sk-child'></div>
        <div class='sk-circle11 sk-child'></div>
        <div class='sk-circle12 sk-child'></div>
    </div>
</div>
</div>
        <div role="tabpanel" class="tab-pane" id="paraderos"><div id="filtroRutasPuntoParada" class="col-md-4 zonaFiltro tabla1 filtroRutasParaderos filtroRutasPuntoParada">
    <h3>Punto de parada</h3>
    <p>Digite el n&uacute;mero o nombre del paradero para conocer las rutas que paran all&iacute;</p>

    <label for="txtParadero" class="hide">C&oacute;digo del paradero</label><br>
    <input type="text" id="txtParadero" title="C&oacute;digo del paradero" name="txtParadero" class="fnFilter2 form-control" value="" />
    <button id="btnFilter2"><span class="icon-search"></span></button>
    <img style="display: none" src="/info/transmilenio/web/portal/img/logoTrasnmilenioBig.jpg" width="200" alt="Paraderos" title="Paraderos"/>
    <img src="./info/transmilenio/mod/Rutas/img/ParaderosPuntoParada.png" alt="Paraderos" title="Paraderos"/>

    <div>
        <p>
            <a target="_blank" href="https://www.transmilenio.gov.co/publicaciones/150402/publicacionesmapa_interactivo_de_transmilenio/" class="btn btn-red">Mapa interactivo TMSA</a>
        </p>
        <p>
            <a target="_blank" href="https://www.transmilenio.gov.co/plano_de_estaciones_y_portales_de_transmilenio" class="btn btn-red">Planos de estaci&oacute;n</a>
        </p>
    </div>

</div>

<div class="col-md-8" id="contenidoParaderos"></div>

</div>
    </div>

    <script>
        // se utilizan en busqueda.js
        var tokenSesionBusquedaRuta = "9ba0cba2b2712d71939b5b9784e49cf8";
        var tokenDesplegarMapaPlanear = "10e3cf406520be8567c237cd5e137698";
        var urlSesionFiltro = "https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=sesionFiltro".replace(/&amp;/g, '&');
        var requestLTipo = "busqueda";
        var requestLFuncion = "";
        var sessionBusquedaTipofiltro = "tipoServicioTab";

        var rutaBusqueda = 'null';
        var tipoRutaBusqueda = '0';

        var showDetail = '1';
        var detailUrl = 'https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=ruta&amp;idRuta=694&amp;tipoRuta=6&amp;rastro=ruta'.replace(/&amp;/g, '&');

        var host = 'https://www.transmilenio.gov.co/';
    </script>

        
        
        <div class="footer-share-options">
            <div class="col-lg-7 col-md-6 col-xs-2 share-options bottom-redes">
                <ul class="nav nav-pills">
                    <li class="share-print" role="presentation"><a title="Imprimir" href="javascript:window.print(); void 0;"><span class="fa fa-print fa-2x" aria-hidden="true"></span><span class="hidden">Imprimir</span></a></li>
                                        <li class="share-print" role="presentation"><a id="bnt-play-vozme" onclick="init_vozme();" title="Leer contenido" href="javascript: void 0;"><span id="vozme" data-url-init="https://www.transmilenio.gov.co/loader.php?lServicio=Tools2&amp;lTipo=vozme&amp;lFuncion=init" data-url-main="https://www.transmilenio.gov.co/loader.php?lServicio=Tools2&amp;lTipo=vozme" data-token="f5f045e50b46930d85b3e5722b602460" class="fa fa-volume-up fa-2x" aria-hidden="true"></span><span class="hidden">Leer contenido</span></a></li>
                </ul>
                <div id="block-play-vozme" style="display:none; padding-top: 20px;"></div>
            </div>
        </div>
    </div>
</div>


        <div class='bloqueZona5  tipoDisplay'><div class="tabla1 tablaBloque2378 box-newsletter "
    >
            <h2>
                        <span class="nxBlockTitle">Suscr&iacute;bete a TransMi al D&iacute;a</span>
        </h2>
    
    <div class="contenido1">
        <p>¡Recibe las novedades de TransMilenio en tu email con TransMi al Día!</p>
<a class="btn" href="/loader.php?lServicio=Newsletter">Suscribirme</a>
    </div>
</div></div>
    </div>
</div>

<footer>
    <div class="container">
        <div class="nxBlock nxBlock2379 nxBlockDesign1 nxBlockDynamic
 nxBlockDynamicLayout4 zone-title News no-home"
     >
            <h2>
                        <span class="nxBlockTitle">Tambi&eacute;n te puede interesar</span>
        </h2>
    
    <div class="defaultDynamic blockContent">
        
<div class="slider2379">
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152658/para-finales-de-este-ano-bogota-tendra-la-flota-electrica-mas-grande-del-mundo-superada-solo-por-china/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152658.webp" alt="imagen Para finales de este a&ntilde;o, Bogot&aacute; tendr&aacute; la flota el&eacute;ctrica m&aacute;s grande del mundo, superada solo por China">
                            </div>
            <div class="rollover-box" data-description="M&aacute;s de 30.000 usuarios al d&iacute;a ya se benefician gracias a los 172 buses ciento por ciento el&eacute;ctricos que entraron en operaci&oacute;n para prestar su servicio desde Fontib&oacute;n.">
                <p class="title ">Para finales de este a&ntilde;o, Bogot&aacute; tendr&aacute; la flota el&eacute;ctrica m&aacute;s grande del mundo, superada solo por China</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152658/para-finales-de-este-ano-bogota-tendra-la-flota-electrica-mas-grande-del-mundo-superada-solo-por-china/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">14 de Febrero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152642/dos-nuevas-rutas-del-sitp-conectan-las-localidades-de-san-cristobal-y-chapinero/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152642.webp" alt="imagen Dos nuevas rutas del SITP conectan las localidades de San Crist&oacute;bal y Chapinero">
                            </div>
            <div class="rollover-box" data-description="Desde este 31 de enero de 2022 se sumaron al SITP dos nuevas rutas que conectan el sector de San Crist&oacute;bal y Chapinero beneficiando a los ciudadanos que a diario se movilizan entre estas dos localidad">
                <p class="title ">Dos nuevas rutas del SITP conectan las localidades de San Crist&oacute;bal y Chapinero</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152642/dos-nuevas-rutas-del-sitp-conectan-las-localidades-de-san-cristobal-y-chapinero/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">31 de Enero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152625/mas-de-15-mil-acciones-en-pro-de-la-seguridad-y-convivencia-dentro-del-sistema/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152625.webp" alt="imagen M&aacute;s de 15 mil acciones en pro de la seguridad y convivencia dentro del Sistema">
                            </div>
            <div class="rollover-box" data-description="Continuamos trabajando de forma coordinada entre el comando de Polic&iacute;a de TransMilenio y la Direcci&oacute;n T&eacute;cnica de Seguridad para avanzar en acciones de seguridad en el Sistema.">
                <p class="title ">M&aacute;s de 15 mil acciones en pro de la seguridad y convivencia dentro del Sistema</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152625/mas-de-15-mil-acciones-en-pro-de-la-seguridad-y-convivencia-dentro-del-sistema/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">11 de Enero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152623/perfil-de-alvaro-jose-rengifo-campo-nuevo-gerente-general-de-transmilenio-sa/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152623.webp" alt="imagen Perfil de &Aacute;lvaro Jos&eacute; Rengifo Campo, nuevo Gerente General de TRANSMILENIO S.A.">
                            </div>
            <div class="rollover-box" data-description="&Aacute;lvaro Jos&eacute; Rengifo Campo es un vallecaucano de 40 a&ntilde;os, comprometido con trabajar por la comunidad y promover equidad.">
                <p class="title ">Perfil de &Aacute;lvaro Jos&eacute; Rengifo Campo, nuevo Gerente General de TRANSMILENIO S.A.</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152623/perfil-de-alvaro-jose-rengifo-campo-nuevo-gerente-general-de-transmilenio-sa/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">10 de Enero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152620/se-adjudico-la-licitacion-de-las-nuevas-puertas-para-las-estaciones-de-transmilenio/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152620.webp" alt="imagen Se adjudic&oacute; la licitaci&oacute;n de las nuevas puertas para las estaciones de TransMilenio">
                            </div>
            <div class="rollover-box" data-description="En audiencia p&uacute;blica fue adjudicada la licitaci&oacute;n para la implementaci&oacute;n y mantenimiento de 693 puertas autom&aacute;ticas de 24 estaciones del Sistema">
                <p class="title ">Se adjudic&oacute; la licitaci&oacute;n de las nuevas puertas para las estaciones de TransMilenio</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152620/se-adjudico-la-licitacion-de-las-nuevas-puertas-para-las-estaciones-de-transmilenio/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">03 de Enero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152621/abece-sobre-adjudicacion-de-puertas/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152621.webp" alt="imagen Abec&eacute; sobre adjudicaci&oacute;n de puertas">
                            </div>
            <div class="rollover-box" data-description="Conoce toda la informaci&oacute;n de la nueva adjudicaci&oacute;n de puertas en el Sistema">
                <p class="title ">Abec&eacute; sobre adjudicaci&oacute;n de puertas</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152621/abece-sobre-adjudicacion-de-puertas/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">03 de Enero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152618/ajuste-en-la-tarifa-del-sistema-integrado-de-transporte-publico-para-2022/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152618.webp" alt="imagen Ajuste en la tarifa del Sistema Integrado de Transporte P&uacute;blico para 2022">
                            </div>
            <div class="rollover-box" data-description="El incremento tarifario ser&aacute; de $150 pesos desde el 11 de enero de 2022, el m&iacute;nimo posible para garantizar la operaci&oacute;n del Sistema.">
                <p class="title ">Ajuste en la tarifa del Sistema Integrado de Transporte P&uacute;blico para 2022</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152618/ajuste-en-la-tarifa-del-sistema-integrado-de-transporte-publico-para-2022/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">27 de Enero de 2022</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152612/mi-transmi-en-mapas-una-herramienta-con-34-mapas-divididos-en-5-capitulos/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152612.webp" alt="imagen Mi TransMi en mapas: una herramienta con 34 mapas divididos en 5 cap&iacute;tulos">
                            </div>
            <div class="rollover-box" data-description="TransMilenio lanz&oacute; hoy en el Planetario de Bogot&aacute;, la edici&oacute;n digital 2020 del libro &quot;Mi Transmi en Mapas&quot;.">
                <p class="title ">Mi TransMi en mapas: una herramienta con 34 mapas divididos en 5 cap&iacute;tulos</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152612/mi-transmi-en-mapas-una-herramienta-con-34-mapas-divididos-en-5-capitulos/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">21 de Diciembre de 2021</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/151584/formulacion-de-plan-anticorrupcion-y-atencion-al-ciudadano-2022/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_151584.webp" alt="imagen Formulaci&oacute;n de Plan anticorrupci&oacute;n y atenci&oacute;n al ciudadano 2022">
                            </div>
            <div class="rollover-box" data-description="La Empresa de Transporte del Tercer Milenio -TRANSMILENIO S.A., consciente de la importancia de construir estrategias que conlleven a la lucha contra la corrupci&oacute;n">
                <p class="title ">Formulaci&oacute;n de Plan anticorrupci&oacute;n y atenci&oacute;n al ciudadano 2022</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/151584/formulacion-de-plan-anticorrupcion-y-atencion-al-ciudadano-2022/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">20 de Diciembre de 2021</p>
        </a>
            </div>
        <div class="item nxImgAdjustHeight ">
                <a href="https://www.transmilenio.gov.co/publicaciones/152583/seminario-de-seguridad-en-sistemas-de-transporte-masivo/"
            data-anim-hover=""
           class="content-box   inFocusdes">
            <div class="image">
                <img src="/mod/Bloques/img/400x400.gif" data-lazy="/info/transmilenio/media/pubInt/thumbs/thpubInt_400X400_152583.webp" alt="imagen Seminario de seguridad en sistemas de transporte masivo">
                            </div>
            <div class="rollover-box" data-description="El objetivo principal de este seminario es generar procesos reflexivos sobre el impacto que representan para la operaci&oacute;n de los sistemas de transporte p&uacute;blico masivo.">
                <p class="title ">Seminario de seguridad en sistemas de transporte masivo</p>
            </div>
        </a>
        <a href="https://www.transmilenio.gov.co/publicaciones/152583/seminario-de-seguridad-en-sistemas-de-transporte-masivo/"
            data-anim-hover=""
           class="new-tools-box   inFocusdes"
           title="date">
            <p class="category">Noticias</p>
            <p class="date">01 de Diciembre de 2021</p>
        </a>
            </div>
    </div>


<script>$(document).ready(function(){$(".slider2379").slick({accessibility:false,fade:false,respondTo:"window",prevArrow:"<button type='button' class='slick-prev' title='Anterior'><span class='sr-only'>Anterior</span></button>",nextArrow:"<button type='button' class='slick-next' title='Siguiente'><span class='sr-only'>Siguiente</span></button>",lazyLoad:"ondemand",slidesToShow:3,slidesToScroll:3,arrows:true,dots:true,autoplay:false,autoplaySpeed:5000,dotsClass:"dotsDynamic",responsive:[{"breakpoint":768,"settings":{"rows":1,"slidesToScroll":1,"slidesToShow":2,"slidesPerRow":2,"swipeToSlide":true,"dotsClass":"slick-dots"}},{"breakpoint":480,"settings":{"arrows":false,"rows":1,"slidesToScroll":1,"slidesToShow":1,"slidesPerRow":1,"swipeToSlide":true,"dotsClass":"slick-dots"}}]}).slickAnimation();$(".playslider2379").on("click", function(){var $pauseBtn = $(this);if ($pauseBtn.hasClass("fa-play")){$(".slider2379").slick("slickPlay");$pauseBtn.removeClass("fa-play");$pauseBtn.addClass("fa-pause");} else {$(".slider2379").slick("slickPause");$pauseBtn.removeClass("fa-pause");$pauseBtn.addClass("fa-play");}});});</script>
<script>
    if (/Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent) || $(window).width() <= 560) {
        document.addEventListener('touchmove', function (e) {
            $.each($('a.inFocusdes'), function (i, val) {
                var rollover = $(this).children('div.rollover-box');
                var description = rollover.data('description');
                if (description !== undefined && description !== '') {
                    var html = rollover.html();
                    rollover.data('description', '');
                    rollover.html(html + '<p class="description">' + description + '</p>');
                    $(this).removeClass("inFocusdes");
                    $(this).children('div.rollover-box').removeAttr('data-description');
                }
            });
        });
    } else {
        $('a.inFocusdes').mouseenter(function () {
            var rollover = $(this).children('div.rollover-box');
            var description = rollover.data('description');
            if (description !== undefined && description !== '') {
                var html = rollover.html();
                rollover.data('description', '');
                rollover.html(html + '<p class="description">' + description + '</p>');
                $(this).removeClass("inFocusdes");
                $(this).children('div.rollover-box').removeAttr('data-description');
            }
        });
        setTimeout(function () {
            $('a.inFocusdes').mouseenter();
        }, 3000);
    }
</script>

    </div>
</div>
<div class="tabla1 tablaBloque2580 horario "
    >
    
    <div class="contenido1">
        <div id="accordion-red1">
    <div class="card">
        <div class="card-header" id="headingRed1">
            <button data-slick="2580" class="btn btn-link collapsed btn-collapse-2580 btn-collapse"
                data-toggle="collapse" data-target="#collapseRed1" aria-expanded="false" aria-controls="collapseRed1">
                Enlaces de interés <i class="fa fa-chevron-circle-down" style="float: right; font-size: 20px;"></i>
            </button>
        </div>
        <div id="collapseRed1" class="collapse" aria-labelledby="headingRed1" data-parent="#accordion-red1">
            <div class="card-body">
                <div class='bloqueZona3  tipoDisplay'><div class="nxBlock nxBlock2552 nxBlockDesign1 nxBlockDynamic
 nxBlockDynamicLayout1 vinculos"
     >
    
    <div class="defaultDynamic blockContent">
        
    <div class="slider2552">
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/146168/medio-de-pago-de-transmilenio/"
                    data-anim-hover=""
                                      title="Para ingresar a cualquiera de los servicios del SITP (troncal, alimentador, urbano, complementario y especial) debe adquirir y/o recargar previamente una tarjeta tipo moneder....">
                                                                                    <span class="icon-pagos mediaPosition"></span>
                                                                <p class="title titlePosition ">Medios de pagos</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/146280/tarifas/"
                    data-anim-hover=""
                                      title="La tarifa se aplica al validar la entrada en los torniquetes de las estaciones o portales del Sistema TransMilenio y en los torniquetes de los buses de los servicios zonales del SITP (Urbano, Complementario y Especial....">
                                                                                    <span class="icon-tarifas mediaPosition"></span>
                                                                <p class="title titlePosition ">Tarifas</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/149036/mi-plan-viaje-de-transmilenio/"
                    data-anim-hover=""
                                      title="Mi plan viaje de TransMilenio">
                                                                                    <span class="icon-viaje mediaPosition"></span>
                                                                <p class="title titlePosition ">Mi plan de viaje</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/146297/defensoria-del-usuario-de-transmilenio/"
                    data-anim-hover=""
                                      title="La Defensor&iacute;a del Ciudadano Usuario del SITP, es una figura nueva que TRANSMILENIO ....">
                                                                                    <span class="icon-defensoria mediaPosition"></span>
                                                                <p class="title titlePosition ">Defensor del Ciudadano de TM</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/151045/recuperar-saldo-de-la-tarjeta-tullave/"
                    data-anim-hover=""
                                      title="Recuperar saldo de la tarjeta TuLlave">
                                                                                    <span class="icon-saldo mediaPosition"></span>
                                                                <p class="title titlePosition ">Recuperar el Saldo</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/151044/bloqueo-de-la-tarjeta-tullave/"
                    data-anim-hover=""
                                      title="Bloqueo de la tarjeta TuLlave">
                                                                                    <span class="icon-tarjetas mediaPosition"></span>
                                                                <p class="title titlePosition ">Bloqueo de Tarjeta</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/151046/beneficios-de-la-tarjeta-tullave/"
                    data-anim-hover=""
                                      title="Beneficios de la tarjeta TuLlave">
                                                                                    <span class="icon-tullave mediaPosition"></span>
                                                                <p class="title titlePosition ">Beneficios TuLlave</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/146291/si-hay-empleo-para-ser-operadores-de-transmilenio/"
                    data-anim-hover=""
                                      title="El Sistema Integrado de Transporte P&uacute;blico - SITP- generar&aacute; 2....">
                                                                                    <span class="icon-empleo mediaPosition"></span>
                                                                <p class="title titlePosition ">Empleo</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="http://www.bogota.gov.co/sdqs/consultar-peticion"
                    data-anim-hover=""
                                      title="Estado de su petici&oacute;n">
                                                                                    <span class="icon-peticion mediaPosition"></span>
                                                                <p class="title titlePosition ">Estado de su petici&oacute;n</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/149180/estadisticas-de-oferta-y-demanda-del-sistema-integrado-de-transporte-publico-sitp/"
                    data-anim-hover=""
                                      title="Estad&iacute;sticas de oferta y demanda del Sistema Integrado de Transporte P&uacute;blico - SITP">
                                                                                    <span class="icon-cifras mediaPosition"></span>
                                                                <p class="title titlePosition ">TransMi en Cifras</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/147930/wifi-bogota-en-transmilenio/"
                    data-anim-hover=""
                                      title="WiFi Bogot&aacute; en TransMilenio">
                                                                                    <span class="icon-wifi mediaPosition"></span>
                                                                <p class="title titlePosition ">Estaciones Wifi</p>
                                    </a>
            </div>
                    <div class="item textPosition">
                <a href="https://www.transmilenio.gov.co/publicaciones/146210/cajeros-automaticos/"
                    data-anim-hover=""
                                      title="Cajeros Autom&aacute;ticos ">
                                                                                    <span class="icon-cajeros mediaPosition"></span>
                                                                <p class="title titlePosition ">Cajeros en TransMI</p>
                                    </a>
            </div>
            </div>
    
    <script>$(document).ready(function(){$(".slider2552").slick({accessibility:false,fade:false,respondTo:"window",prevArrow:"<button type='button' class='slick-prev' title='Anterior'><span class='sr-only'>Anterior</span></button>",nextArrow:"<button type='button' class='slick-next' title='Siguiente'><span class='sr-only'>Siguiente</span></button>",lazyLoad:"ondemand",slidesToShow:4,slidesToScroll:4,arrows:true,dots:true,autoplay:false,autoplaySpeed:5000,dotsClass:"dotsDynamic",responsive:[{"breakpoint":768,"settings":{"rows":1,"slidesToScroll":1,"slidesToShow":1,"slidesPerRow":1,"swipeToSlide":true,"dotsClass":"slick-dots"}},{"breakpoint":480,"settings":{"arrows":false,"rows":1,"slidesToScroll":1,"slidesToShow":1,"slidesPerRow":1,"swipeToSlide":true,"dotsClass":"slick-dots"}}]}).slickAnimation();$(".playslider2552").on("click", function(){var $pauseBtn = $(this);if ($pauseBtn.hasClass("fa-play")){$(".slider2552").slick("slickPlay");$pauseBtn.removeClass("fa-play");$pauseBtn.addClass("fa-pause");} else {$(".slider2552").slick("slickPause");$pauseBtn.removeClass("fa-pause");$pauseBtn.addClass("fa-play");}});});</script>

    </div>
</div>
</div>
            </div>
        </div>
    </div>
</div>
<script>
    $(document).ready(function () {
        $(".btn-collapse-2580").click(function () {

            $(".nxBlock2552").find(".slick-prev").click();
        });

    });
</script>
    </div>
</div><div class="tabla1 tablaBloque2575 horario "
    >
    
    <div class="contenido1">
        <div id="accordion-notificaciones">
  <div class="card">
    <div class="card-header" id="headingNotificaciones">
        <button
          class="btn btn-link collapsed btn-collapse" data-toggle="collapse" data-target="#collapseNotificaciones" aria-expanded="false"
          aria-controls="collapseNotificaciones">
          Notificaciones Judiciales <i class="fa fa-chevron-circle-down" style="float: right; font-size: 20px;"></i>
        </button>
    </div>
    <div id="collapseNotificaciones" class="collapse" aria-labelledby="headingNotificaciones" data-parent="#accordion-notificaciones">
      <div class="card-body">
        <div class='bloqueZona3  tipoDisplay'><div class="tabla1 tablaBloque2577 container "
    >
    
    <div class="contenido1">
        <p style="font-size: 14px;">Señor usuario: Favor dirigir sus peticiones, quejas, reclamos o solicitudes, a la cuenta http://www.bogota.gov.co/sdqs , dado que el correo: 
<a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="f19f9e85989798929092989e9f9482df9b8495989298909d9482b18583909f829c989d949f989edf969e87df929e">[email&#160;protected]</a>, es utilizado únicamente, por el software para notificaciones electrónicas, por lo tanto, cualquier mensaje que sea enviado a esta dirección no será procesado por nuestro sistema.</p>
    </div>
</div></div>
      </div>
    </div>
  </div>
</div>
    </div>
</div><div class="tabla1 tablaBloque2647 horario "
    >
    
    <div class="contenido1">
        <div id="accordion-red">
    <div class="card">
      <div class="card-header" id="headingRed">
          <button id="btn-collapse" 
          data-slick="2576" class="btn btn-link collapsed btn-collapse-2576 btn-collapse"  data-toggle="collapse" data-target="#collapseRed" aria-expanded="false"
            aria-controls="collapseRed">
            Red de portales <i class="fa fa-chevron-circle-down" style="float: right; font-size: 20px;"></i>
          </button>
      </div>
      <div id="collapseRed" class="collapse" aria-labelledby="headingRed" data-parent="#accordion-red">
        <div class="card-body">
          <div class='bloqueZona3  tipoDisplay'><div class="nxBlock nxBlock2352 nxBlockDesign1 nxBlockDynamic
 nxBlockDynamicLayout6 "
     >
    
    <div class="defaultDynamic blockContent">
            <div class="slider2352">
                    <div class="item">
                <a href="http://www.movilidadbogota.gov.co/web/"
                    data-anim-hover=""
                    title="Alcald&iacute;a de Bogot&aacute;">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_290040.webp" alt="Alcald&iacute;a de Bogot&aacute;">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="https://www.contraloria.gov.co/"
                    data-anim-hover=""
                    title="Contralor&iacute;a">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_290038.webp" alt="Contralor&iacute;a">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="http://www.metrodebogota.gov.co/"
                    data-anim-hover=""
                    title="Metro de Bogot&aacute;">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_290037.webp" alt="Metro de Bogot&aacute;">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="https://www.ideca.gov.co/"
                    data-anim-hover=""
                    title="Ideca">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_292338.webp" alt="Ideca">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="https://www.terminaldetransporte.gov.co/"
                    data-anim-hover=""
                    title="La Terminal">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_290042.webp" alt="La Terminal">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="http://www.veeduriadistrital.gov.co/"
                    data-anim-hover=""
                    title="Veedur&iacute;a">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_291523.webp" alt="Veedur&iacute;a">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="http://www.personeriabogota.gov.co/"
                    data-anim-hover=""
                    title="Personer&iacute;a de Bogot&aacute;">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_290061.webp" alt="Personer&iacute;a de Bogot&aacute;">
                                            </div>
                </a>
            </div>
                    <div class="item">
                <a href="https://www.idu.gov.co"
                    data-anim-hover=""
                    title="IDU">
                    <div class="image">
                        <img src="/mod/Bloques/img/200x200.gif" data-lazy="/info/transmilenio/media/galeria/thumbs/thgaleria_200X200_291895.webp" alt="IDU">
                                            </div>
                </a>
            </div>
            </div>

    
    <script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>$(document).ready(function(){$(".slider2352").slick({accessibility:false,fade:false,respondTo:"window",prevArrow:"<button type='button' class='slick-prev' title='Anterior'><span class='sr-only'>Anterior</span></button>",nextArrow:"<button type='button' class='slick-next' title='Siguiente'><span class='sr-only'>Siguiente</span></button>",lazyLoad:"ondemand",slidesToShow:4,slidesToScroll:1,arrows:true,dots:true,autoplay:true,autoplaySpeed:5000,dotsClass:"dotsDynamic",responsive:[{"breakpoint":768,"settings":{"rows":1,"slidesToScroll":1,"slidesToShow":2,"slidesPerRow":2,"swipeToSlide":true,"dotsClass":"slick-dots"}},{"breakpoint":480,"settings":{"arrows":false,"rows":1,"slidesToScroll":1,"slidesToShow":1,"slidesPerRow":1,"swipeToSlide":true,"dotsClass":"slick-dots"}}]}).slickAnimation();$(".playslider2352").on("click", function(){var $pauseBtn = $(this);if ($pauseBtn.hasClass("fa-play")){$(".slider2352").slick("slickPlay");$pauseBtn.removeClass("fa-play");$pauseBtn.addClass("fa-pause");} else {$(".slider2352").slick("slickPause");$pauseBtn.removeClass("fa-pause");$pauseBtn.addClass("fa-play");}});});</script>

    </div>
</div>
</div>
        </div>
      </div>
    </div>
  </div>
<script>
    $(document).ready(function () {
        $(".btn-collapse-2576").click(function () {

            $(".nxBlock2352").find(".slick-prev").click();
        });

    });
</script>
    </div>
</div>
    </div>
    <div id="footer">
        <div class="tabla1 tablaBloque2578 container "
    >
    
    <div class="contenido1">
        <div class="container" id="escritorio-footer">
    <div class="row">
        <div class="col-md-6">
            <div class='bloqueZona4  tipoDisplay'><div class="tabla1 tablaBloque2248  "
    >
            <h2>
                        <span class="nxBlockTitle">Contacto</span>
        </h2>
    
    <div class="contenido1">
        <p style="padding: 5px 0px !important;">PBX: (+ 57)  6012203000 opc. 1 o 2 | Línea Fija: (+ 57) 6014824304</p>
<p style="padding: 5px 0px !important;">Horario de atención:07:00 am - 4:30 pm de Lunes a Viernes.</p>
<p>Dirección:<br /> Av. Eldorado No. 69 - 76 Edificio Elemento ,Torre1, Piso 2. <br /> Bogotá D.C. (Colombia) </p>
<p>Ventanilla Virtual <br /> <a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="196b787d707a787a707677596d6b78776a7470757c777076377e766f377a76">[email&#160;protected]</a> , horario 7:00 am a 4:30 pm
<p> Código Postal 111071</p>
    </div>
</div></div>
        </div>
        <div class="col-md-3">
            <div class='bloqueZona4  tipoDisplay'><div class="nxBlock nxBlock2202 nxBlockDesign1 nxBlockEnlaces typeList ">
            <h2>
                        <span class="nxBlockTitle">A un clic</span>
        </h2>
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2202">
                            <a class="section lista-footer" target="_blank"
                href="http://www.bogota.gov.co/sdqs"
                   title="Enlace a Peticiones, quejas, reclamos">
                     <strong>Peticiones, quejas, reclamos</strong>                 </a>
                                            <a class="section lista-footer" target="_blank"
                href="https://www.transmilenio.gov.co/preguntas-frecuentes/"
                   title="Enlace a Zona de Preguntas frecuentes.">
                     <strong>Zona de Preguntas frecuentes.</strong>                 </a>
                                            <a class="section lista-footer" target="_blank"
                href="https://www.transmilenio.gov.co/mapa-del-sitio"
                   title="Enlace a Mapa del sitio">
                     <strong>Mapa del sitio</strong>                 </a>
                                            <a class="section lista-footer" 
                href="https://www.transmilenio.gov.co/loader.php?lServicio=Newsletter"
                   title="Enlace a T&eacute;rminos y condiciones">
                     <strong>T&eacute;rminos y condiciones</strong>                 </a>
                                            <a class="section lista-footer" 
                href="#"
                   title="Enlace a Suscribete a TransMI al Dia">
                     <strong>Suscribete a TransMI al Dia</strong>                 </a>
                                    </div>
    </div>
</div>
</div>
        </div>
        <div class="col-md-3">
            <div class="row">
                <div class="row logos-footer text-right" style="margin-left: 90px;
                    margin-bottom: 10px;">
                    <div class='bloqueZona4  tipoDisplay'>
            
            
                    <img class="img-responsive " src="https://www.transmilenio.gov.co/info/transmilenio/media/bloque2357.png" id="bloqueImg2357" alt="Imagen"/>
                
        </div>
                </div>
                <div class="row social-networks text-center no-padding">
                    <div class='bloqueZona4  tipoDisplay'><div class="nxBlock nxBlock2353 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2353">
                            <a class="section icon-facebook" target="_blank"
                href="https://www.facebook.com/TransMilenio"
                   title="Enlace a Facebook">
                     <strong>Facebook</strong>                 </a>
                                            <a class="section icon-twitter" target="_blank"
                href="https://twitter.com/TransMilenio"
                   title="Enlace a Twitter">
                     <strong>Twitter</strong>                 </a>
                                            <a class="section icon-instagram" target="_blank"
                href="https://www.instagram.com/TransMilenio/"
                   title="Enlace a Instagram">
                     <strong>Instagram</strong>                 </a>
                                            <a class="section icon-youtube" target="_blank"
                href="https://www.youtube.com/user/OFICIALTRANSMILENIO"
                   title="Enlace a Youtube">
                     <strong>Youtube</strong>                 </a>
                                            <a class="section icon-rss" target="_blank"
                href="https://www.transmilenio.gov.co/loader.php?lServicio=RSS"
                   title="Enlace a Rss">
                     <strong>Rss</strong>                 </a>
                                    </div>
    </div>
</div>
</div>
                </div>
            </div>
        </div>
    </div>
    <div class="row">
        <div class="col-md-4 contenedor-reconicimientos">
            <h3>Reconocimientos</h3>
            <div class="">
                <div class="container-sellos row">
                    <div>
                        <a title="El producto que usted está viendo ha sido certificado con EL SELLO DE EXCELENCIA" target="_blank"
                            href="https://sellodeexcelencia.gov.co/detalle/1986"><img style="margin: 10px;" width="50"
                                src="info/transmilenio/media/galeria291921.png" alt="sellos de excelencia de 85"></a>
                        <a title="El producto que usted está viendo ha sido certificado con EL SELLO DE EXCELENCIA" target="_blank"
                            href="https://sellodeexcelencia.gov.co/detalle/1985"><img style="margin: 10px;" width="50"
                                src="info/transmilenio/media/galeria291921.png" alt="sellos de excelencia de 86"></a>
                        <a title="El producto que usted está viendo ha sido certificado con EL SELLO DE EXCELENCIA" target="_blank"
                            href="https://sellodeexcelencia.gov.co/detalle/2030"><img style="margin: 10px;" width="50"
                                src="info/transmilenio/media/galeria291921.png" alt="sellos de excelencia de 2030"></a>
                    </div>
                    <p style="margin-left: -217px; text-align: center;">Sellos de excelencia<br> Datos Abiertos</p>
                </div>
            </div>
        </div>
        <div class="col-md-4">
        </div>
        <div class="col-md-4" style="margin-top: 75px;">
            <div class="row">
                <div style="text-align: right;" class="col-md-7"><a title="colombia.co informacion de todos los eventos y turismo" target="_blank"
                        href="https://www.colombia.co/"><img width="40" src="info/transmilenio/media/galeria291920.png"
                            alt="colombia.co informacion de todos los eventos y turismo"></a></div>
                <div class="col-md-5">
                    <a title="Bienvenido a GOV.CO. Encuentra trámites, servicios e información del Estado colombiano." target="_blank" href="https://www.gov.co/">
                        <img style="margin: 15px;" width="80" src="info/transmilenio/media/galeria291919.png"
                            alt=" Bienvenido a GOV.CO. Encuentra trámites, servicios e información del Estado colombiano.">
                    </a>
                </div>
            </div>
        </div>
    </div>
    <div class="col text-center">
        <div class='bloqueZona4  tipoDisplay'><div class="tabla1 tablaBloque2275  "
    >
    
    <div class="contenido1">
        <style type="text/css">
    @media (min-width: 280px) and (max-width: 1279px) {
        .footer-texto-escritorio {
            display: none;
            font-size: 12px;
        }
    }

    @media (min-width: 1280px) and (max-width: 3440px) {
        .footer-texto-movil {
            display: none;
            font-size: 12px;
        }
    }
    .footer-texto-escritorio a {
        font-size: 12px;
        color: white;
    }

    .footer-texto-escritorio span {
        color: #FFFFFF;
        font-weight: 500;
        font-size: 16px;
    }
</style>
<br />
<div class="footer-texto-escritorio">Todos los derechos reservados - Prohibida su reproducción parcial o total<a href="https://estradigital.com/">
    <br> © 2022 TRANSMILENIO S.A - Desarrollo Nexura</a></div>
<div class="footer-texto-movil">© 2022 TRANSMILENIO S.A </div>
    </div>
</div></div>
    </div>
</div>

<div class="container" id="movil-footer">
    <div class="row">
        <div class="col-md-3">
            <div id="accordionContactenos">
                <div class="card">
                    <div class="card-header" id="headingContactenos">
                        <div class="mb-0">
                            <button
                                style="display: flex; justify-content: space-between; font-size: 20px; width: 100%; color: white; background: #000000;  text-align: center;"
                                class="btn btn-link collapsed" data-toggle="collapse" data-target="#collapsecontactenos"
                                aria-expanded="false" aria-controls="collapsecontactenos">
                                Contáctenos <i class="fa fa-sort-down"></i>
                            </button>
                        </div>
                    </div>
                    <div id="collapsecontactenos" class="collapse" aria-labelledby="headingContactenos"
                        data-parent="#accordionContactenos">
                        <div class="card-body">
                            <div class='bloqueZona4  tipoDisplay'><div class="tabla1 tablaBloque2248  "
    >
            <h2>
                        <span class="nxBlockTitle">Contacto</span>
        </h2>
    
    <div class="contenido1">
        <p style="padding: 5px 0px !important;">PBX: (+ 57)  6012203000 opc. 1 o 2 | Línea Fija: (+ 57) 6014824304</p>
<p style="padding: 5px 0px !important;">Horario de atención:07:00 am - 4:30 pm de Lunes a Viernes.</p>
<p>Dirección:<br /> Av. Eldorado No. 69 - 76 Edificio Elemento ,Torre1, Piso 2. <br /> Bogotá D.C. (Colombia) </p>
<p>Ventanilla Virtual <br /> <a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="f78596939e9496949e9899b783859699849a9e9b92999e98d9909881d99498">[email&#160;protected]</a> , horario 7:00 am a 4:30 pm
<p> Código Postal 111071</p>
    </div>
</div></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="col-md-3">
            <div id="accordionAunclick">
                <div class="card">
                    <div class="card-header" id="headingAunclick">
                        <div class="mb-0">
                            <button
                                style="display: flex; justify-content: space-between; font-size: 20px; width: 100%; color: white; background: #000000;  text-align: center;"
                                class="btn btn-link collapsed" data-toggle="collapse" data-target="#collapseAunclick"
                                aria-expanded="false" aria-controls="collapseAunclick">
                                A un Clic <i class="fa fa-sort-down"></i>
                            </button>
                        </div>
                    </div>
                    <div id="collapseAunclick" class="collapse" aria-labelledby="headingAunclick"
                        data-parent="#accordionAunclick">
                        <div class="card-body">
                            <div class='bloqueZona4  tipoDisplay'><div class="nxBlock nxBlock2202 nxBlockDesign1 nxBlockEnlaces typeList ">
            <h2>
                        <span class="nxBlockTitle">A un clic</span>
        </h2>
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2202">
                            <a class="section lista-footer" target="_blank"
                href="http://www.bogota.gov.co/sdqs"
                   title="Enlace a Peticiones, quejas, reclamos">
                     <strong>Peticiones, quejas, reclamos</strong>                 </a>
                                            <a class="section lista-footer" target="_blank"
                href="https://www.transmilenio.gov.co/preguntas-frecuentes/"
                   title="Enlace a Zona de Preguntas frecuentes.">
                     <strong>Zona de Preguntas frecuentes.</strong>                 </a>
                                            <a class="section lista-footer" target="_blank"
                href="https://www.transmilenio.gov.co/mapa-del-sitio"
                   title="Enlace a Mapa del sitio">
                     <strong>Mapa del sitio</strong>                 </a>
                                            <a class="section lista-footer" 
                href="https://www.transmilenio.gov.co/loader.php?lServicio=Newsletter"
                   title="Enlace a T&eacute;rminos y condiciones">
                     <strong>T&eacute;rminos y condiciones</strong>                 </a>
                                            <a class="section lista-footer" 
                href="#"
                   title="Enlace a Suscribete a TransMI al Dia">
                     <strong>Suscribete a TransMI al Dia</strong>                 </a>
                                    </div>
    </div>
</div>
</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="col-md-3">
            <div id="accordionReconocimiento">
                <div class="card">
                    <div class="card-header" id="headingReconocimiento">
                        <div class="mb-0">
                            <button
                                style="display: flex; justify-content: space-between; font-size: 20px; width: 100%; color: white; background: #000000;  text-align: center;"
                                class="btn btn-link collapsed" data-toggle="collapse"
                                data-target="#collapseReconocimiento" aria-expanded="false"
                                aria-controls="collapseAunclick">
                                Reconocimientos<i class="fa fa-sort-down"></i>
                            </button>
                        </div>
                    </div>
                    <div id="collapseReconocimiento" class="collapse" aria-labelledby="headingReconocimiento"
                        data-parent="#accordionReconocimiento">
                        <div class="card-body text-center">
                            <div class="">
                                <div class="container-sellos row">
                                    <a title="El producto que usted está viendo ha sido certificado con EL SELLO DE EXCELENCIA" target="_blank"
                                        href="https://sellodeexcelencia.gov.co/detalle/1986"><img style="margin: 10px;"
                                            width="70" src="info/transmilenio/media/galeria291921.png"
                                            alt="sellos de excelencia 86"></a>
                                    <a title="El producto que usted está viendo ha sido certificado con EL SELLO DE EXCELENCIA" target="_blank"
                                        href="https://sellodeexcelencia.gov.co/detalle/1985"><img style="margin: 10px;"
                                            width="70" src="info/transmilenio/media/galeria291921.png"
                                            alt="sellos de excelencia 85"></a>
                                    <a title="El producto que usted está viendo ha sido certificado con EL SELLO DE EXCELENCIA" target="_blank"
                                        href="https://sellodeexcelencia.gov.co/detalle/2030"><img style="margin: 10px;"
                                            width="70" src="info/transmilenio/media/galeria291921.png"
                                            alt="sellos de excelencia de 2030"></a>
                                    <p>Sellos de excelencia<br> Datos
                                        Abierto</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="col-md-3">
            <div class="row" style="text-align: -webkit-center;">
                <div class="row logos-footer">
                    <div class='bloqueZona4  tipoDisplay'></div>
                </div>
            </div>
            <div style="margin-top: 30px;" class="row social-networks text-center no-padding">
                <div class='bloqueZona4  tipoDisplay'><div class="nxBlock nxBlock2353 nxBlockDesign1 nxBlockEnlaces typeList ">
        <div class="blockContent defaultEnlaces ">
        <div class="constructEnlaces2353">
                            <a class="section icon-facebook" target="_blank"
                href="https://www.facebook.com/TransMilenio"
                   title="Enlace a Facebook">
                     <strong>Facebook</strong>                 </a>
                                            <a class="section icon-twitter" target="_blank"
                href="https://twitter.com/TransMilenio"
                   title="Enlace a Twitter">
                     <strong>Twitter</strong>                 </a>
                                            <a class="section icon-instagram" target="_blank"
                href="https://www.instagram.com/TransMilenio/"
                   title="Enlace a Instagram">
                     <strong>Instagram</strong>                 </a>
                                            <a class="section icon-youtube" target="_blank"
                href="https://www.youtube.com/user/OFICIALTRANSMILENIO"
                   title="Enlace a Youtube">
                     <strong>Youtube</strong>                 </a>
                                            <a class="section icon-rss" target="_blank"
                href="https://www.transmilenio.gov.co/loader.php?lServicio=RSS"
                   title="Enlace a Rss">
                     <strong>Rss</strong>                 </a>
                                    </div>
    </div>
</div>
</div>
            </div>

            <div style="margin-top: 30px;" class="row social-networks text-center no-padding">
                <a title="colombia.co informacion de todos los eventos y turismo" target="_blank" href="https://www.colombia.co/"><img width="50"
                        src="info/transmilenio/media/galeria291920.png" alt="colombia.co informacion de todos los eventos y turismo "></a>
                <a target="_blank" href="https://www.gov.co/" title="Bienvenido a GOV.CO. Encuentra trámites, servicios e información del Estado colombiano. link publicacion"><img style="margin-left: 10px;"
                        width="100" src="info/transmilenio/media/galeria291919.png" alt="Bienvenido a GOV.CO. Encuentra trámites, servicios e información del Estado colombiano."></a>
            </div>
        </div>
    </div>
    <div class="col text-center" style="margin-top: 30px; margin-bottom: 50px;">
        <div class='bloqueZona4  tipoDisplay'><div class="tabla1 tablaBloque2275  "
    >
    
    <div class="contenido1">
        <style type="text/css">
    @media (min-width: 280px) and (max-width: 1279px) {
        .footer-texto-escritorio {
            display: none;
            font-size: 12px;
        }
    }

    @media (min-width: 1280px) and (max-width: 3440px) {
        .footer-texto-movil {
            display: none;
            font-size: 12px;
        }
    }
    .footer-texto-escritorio a {
        font-size: 12px;
        color: white;
    }

    .footer-texto-escritorio span {
        color: #FFFFFF;
        font-weight: 500;
        font-size: 16px;
    }
</style>
<br />
<div class="footer-texto-escritorio">Todos los derechos reservados - Prohibida su reproducción parcial o total<a href="https://estradigital.com/">
    <br> © 2022 TRANSMILENIO S.A - Desarrollo Nexura</a></div>
<div class="footer-texto-movil">© 2022 TRANSMILENIO S.A </div>
    </div>
</div></div>
    </div>
</div>
    </div>
</div>
    </div>  
</footer>
<script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script src="/info/transmilenio/web/portal/js/functions.js"></script>

<script type="text/javascript">
    $(document).ready(function($){
        $(".gallery .item a .date").each(function(){$(this).prependTo($(this).parent());});
    });
</script>            <script>
                $(document).ready(function () {
                    $('.tablaGenPagine').DataTable({
                        language: {
                            //                            url: '//cdn.datatables.net/plug-ins/1.10.12/i18n/Spanish.json'
                            url: '/media/plugins/dataTable/1.10.12/resources/lang/es.json'
                        }
                    });
                });
            </script>
                        <script>
                $(document).ready(function () {

                    jQuery.validator.addMethod("email2", function (value, element) {
                        // allow any non-whitespace characters as the host part
                        return this.optional(element) || /^[_a-zA-Z0-9-]+(\.[_a-zA-Z0-9-]+)*@[a-zA-Z0-9-]+(\.[a-zA-Z0-9-]+)*(\.[a-zA-Z]{2,3})$/.test(value);
                    });

                });
            </script>
            
<script src="https://www.transmilenio.gov.co/media/plugins/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/default/js/global.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/vozme/vozme.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/dataTable/1.10.16/js/jquery.dataTables.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/dataTable/1.10.16/js/dataTables.bootstrap.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/dataTable/1.10.16/ext/Responsive-2.2.1/js/dataTables.responsive.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/dataTable/1.10.16/ext/Responsive-2.2.1/js/responsive.bootstrap.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/jqueryValidate/1.12.0/src/localization/messages_es.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/blockUI/2.70.0/js/jquery.blockUI.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/jqueryui/1.12.1/jquery-ui.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/slick/1.6.0/slick.min.js"></script>
<script src="https://www.transmilenio.gov.co/media/plugins/calendar/jquery-timepicker/1.4.4/jquery-ui-timepicker-addon.min.js"></script>
<script src="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/vendor/prettyPhoto/js/jquery.prettyPhoto.js?nxcache=1603835460"></script>
<script src="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/js/buscador.js?nxcache=1603835460"></script>
<script src="https://www.transmilenio.gov.co/mod/Bloques/js/slick-animation.min.js?nxcache=1603835460"></script>
<script src="https://www.transmilenio.gov.co/mod/Bloques/js/bloqueDynamic.js?nxcache=1603835460"></script>
<script src="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/js/global.js?nxcache=1603835460"></script>
<script src="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/js/user.js?nxcache=1603835460"></script>
<script src="https://www.transmilenio.gov.co/info/transmilenio/mod/Rutas/js/busqueda.js?nxcache=1603835460"></script>

</body>
</html>
```