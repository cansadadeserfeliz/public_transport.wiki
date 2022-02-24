Example: https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&lTipo=busqueda&lFuncion=rutaZonal&idRuta=229&tipoRuta=8

```html
<ul class="modPath breadcrumb" id="ocult">
  <li>Usted est&aacute; en: <a href="/" title="Inicio">Inicio</a></li>
  <li><a href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda"
    title="Buscador de rutas">Buscador de rutas</a>
  </li>
  <li>Z8</li>
</ul>
<h3 class="focus">Informaci&oacute;n Ruta Urbanas Z8</h3>
<div class="titleBusq" title="Resultados de B&uacute;squeda"></div>
<div class="containerDescripcion">
  <div class="imgDescRutaZonal"></div>
  <div class="descripcionRutaZonal">
    <p class="parafoDescripcion">Entra a operación la ruta del Servicio Urbano Z8 Auto Norte Est. Terminal - Metrovivienda. Esta ruta pertenece a las zonas Usaquén y Bosa.</p>
  </div>
</div>
<div class="infoRutaCodigo">
  <div class="containerCodigo">
    <div class="codigoRuta">Z8</div>
    <div class="backCodigo"
      style="background: #00608B; width: 100%; height:10px"></div>
  </div>
  <div class="containerInfoListRuta">
    <h4 class="rutaEstacionesNombre">
      Toberín - Metrovivienda                
    </h4>
  </div>
</div>
<br><br>
<div class="tabOpciones">
  <h5 id="recorridoRutaTab"
    class="recorridoRutaTab rutaTabSel">Recorrido</h5>
  <h5 id="caracteristicasRutaTab"
    class="caracteristicasRutaTab">Caracter&iacute;sticas</h5>
</div>
<div class="contentRecorridoRutaTab" id="contentRecorridoRutaTab">
  <div class="convenciones convencionesZonal">
    <h5 class="titleConvenciones">Convenciones</h5>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="label labelConvencion">L-S</span>
        <span class="nombreConvencion">Lunes a S&aacute;bado</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">D-F</span>
        <span class="nombreConvencion">Domingo y Festivo</span>
      </div>
    </div>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="label labelConvencion">CL</span>
        <span class="nombreConvencion">Calle</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">KR</span>
        <span class="nombreConvencion">Carrera</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">AV</span>
        <span class="nombreConvencion">Avenida</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">AC</span>
        <span class="nombreConvencion">Avenida Calle</span>
      </div>
    </div>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="label labelConvencion">AK</span>
        <span class="nombreConvencion">Avenida Carrera</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">DG</span>
        <span class="nombreConvencion">Diagonal</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">TV</span>
        <span class="nombreConvencion">Transversal</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">Br.</span>
        <span class="nombreConvencion">Barrio</span>
      </div>
    </div>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="icon-stack icon-lg">
        <img class="iconConv" src="info/transmilenio/mod/Rutas/img/iconConv.png">
        </span>
        <span class="nombreConvencion">Paradero</span>
      </div>
      <div class="contentConvencion">
        <span class="icon-stack icon-lg">
        <img class="iconConv"
          src="info/transmilenio/mod/Rutas/img/multipleA.jpg"
          alt="M&oacute;dulo de paradero m&uacute;ltiple">
        </span>
        <span class="nombreConvencion">M&oacute;dulo de paradero m&uacute;ltiple</span>
        <img id="imgAyuda" alt="Ayuda para este campo" src="librerias/media/img/help.png">
      </div>
    </div>
  </div>
  <script type="text/javascript">
    $(document).ready(function () {
        $("#imgAyuda").click(function () {
            let message = `<p>&Eacute;ste es un paradero m&uacute;ltiple, compuesto por varios m&oacute;dulos, si desea saber en que m&oacute;dulo realiza la parada el servicio, visualice el recuadro azul al rededor de la letra correspondiente.</p>
    `;
            nxModal({messageText: message, alertType: "info"});
        });
    });
  </script>
  <div class="recorrido">
    <div class="titleRecorrido">
      <h5>Recorrido :</h5>
    </div>
    <input type="radio" name="sentidoRuta" id="checkSentido1"
      class="checkSentido" value="1"
      checked="" title="Toberín"/>
    <label for="checkSentido1" class="labelCheckSentido"
      title="Toberín">Toberín</label>
    <br>
    <input type="radio" name="sentidoRuta" id="checkSentido2"
      class="checkSentido" value="2"
      title="Metrovivienda"/>
    <label for="checkSentido2" class="labelCheckSentido"
      title="Metrovivienda">Metrovivienda</label>
    <br>
    <div class="recorrido1">
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="1 de 105 El servicio para en: Br. San Bernardino XIX y su direcci&oacute;n es KR 95A - CL 75A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4050">
            <span class="ignoreAaa">1. </span>
            Br. San Bernardino XIX                                    </a>
          </div>
          <div class="estDireccion">
            KR 95A - CL 75A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="2 de 105 El servicio para en: Br. Ciudadela El Recreo y su direcci&oacute;n es KR 97C - CL 71 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1826">
            <span class="ignoreAaa">2. </span>
            Br. Ciudadela El Recreo                                    </a>
          </div>
          <div class="estDireccion">
            KR 97C - CL 71 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="3 de 105 El servicio para en: Br. Ciudadela El Recreo y su direcci&oacute;n es KR 98B - CL 69 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1809">
            <span class="ignoreAaa">3. </span>
            Br. Ciudadela El Recreo                                    </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 69 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="4 de 105 El servicio para en: Br. Santiago de Atalayas y su direcci&oacute;n es KR 98B - CL 65 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1810">
            <span class="ignoreAaa">4. </span>
            Br. Santiago de Atalayas                                    </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 65 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="5 de 105 El servicio para en: Parque Público El Recreo y su direcci&oacute;n es CL 63 Sur - KR 95"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1673">
            <span class="ignoreAaa">5. </span>
            Parque Público El Recreo                                    </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 95                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="6 de 105 El servicio para en: Desarrollo Las Margaritas y su direcci&oacute;n es CL 63 Sur - KR 91"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7987">
            <span class="ignoreAaa">6. </span>
            Desarrollo Las Margaritas                                    </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 91                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="7 de 105 El servicio para en: Br. San Bernardino II y su direcci&oacute;n es KR 89 Bis A - CL 62A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1676">
            <span class="ignoreAaa">7. </span>
            Br. San Bernardino II                                    </a>
          </div>
          <div class="estDireccion">
            KR 89 Bis A - CL 62A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="8 de 105 El servicio para en: Colegio Santiago de las Atalayas y su direcci&oacute;n es AK 89B - CL 59C Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8045">
            <span class="ignoreAaa">8. </span>
            Colegio Santiago de las Atalayas                                    </a>
          </div>
          <div class="estDireccion">
            AK 89B - CL 59C Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="9 de 105 El servicio para en: Colegio Santiago de las Atalayas y su direcci&oacute;n es CL 59C Sur - KR 89A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1677">
            <span class="ignoreAaa">9. </span>
            Colegio Santiago de las Atalayas                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 89A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="10 de 105 El servicio para en: Br. La Libertad y su direcci&oacute;n es CL 59C Sur - KR 88H"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1678">
            <span class="ignoreAaa">10. </span>
            Br. La Libertad                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 88H                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="11 de 105 El servicio para en: Br. La Fontana I y II y su direcci&oacute;n es CL 59C Sur - KR 87M"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1679">
            <span class="ignoreAaa">11. </span>
            Br. La Fontana I y II                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87M                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="12 de 105 El servicio para en: Br. Bosa Nova El Porvenir y su direcci&oacute;n es CL 59C Sur - KR 87D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1680">
            <span class="ignoreAaa">12. </span>
            Br. Bosa Nova El Porvenir                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="13 de 105 El servicio para en: Br. Bosa Nova El Porvenir y su direcci&oacute;n es KR 87C - CL 60 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1681">
            <span class="ignoreAaa">13. </span>
            Br. Bosa Nova El Porvenir                                    </a>
          </div>
          <div class="estDireccion">
            KR 87C - CL 60 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="14 de 105 El servicio para en: Br. Bosa Nova y su direcci&oacute;n es CL 62 Sur - KR 86B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1682">
            <span class="ignoreAaa">14. </span>
            Br. Bosa Nova                                    </a>
          </div>
          <div class="estDireccion">
            CL 62 Sur - KR 86B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="15 de 105 El servicio para en: Br. La Paz y su direcci&oacute;n es AV. C. de Cali - CL 61A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4365">
            <span class="ignoreAaa">15. </span>
            Br. La Paz                                    </a>
          </div>
          <div class="estDireccion">
            AV. C. de Cali - CL 61A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="16 de 105 El servicio para en: La Paz Bosa y su direcci&oacute;n es AV. Bosa - KR 82I"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8271">
            <span class="ignoreAaa">16. </span>
            La Paz Bosa                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 82I                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="17 de 105 El servicio para en: Br. Argelia II y su direcci&oacute;n es AV. Bosa - KR 81C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8272">
            <span class="ignoreAaa">17. </span>
            Br. Argelia II                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 81C                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="18 de 105 El servicio para en: Colegio Claretiano y su direcci&oacute;n es AV. Bosa - KR 80H"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8273">
            <span class="ignoreAaa">18. </span>
            Colegio Claretiano                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80H                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="19 de 105 El servicio para en: Urb. Clarelandia y su direcci&oacute;n es AV. Bosa - KR 80B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8218">
            <span class="ignoreAaa">19. </span>
            Urb. Clarelandia                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="20 de 105 El servicio para en: Br. José Antonio Galán y su direcci&oacute;n es AV. A. Mejía - CL 58IBis Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1016">
            <span class="ignoreAaa">20. </span>
            Br. José Antonio Galán                                    </a>
          </div>
          <div class="estDireccion">
            AV. A. Mejía - CL 58IBis Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="21 de 105 El servicio para en: Br. Roma y su direcci&oacute;n es AV. A. Mejía - CL 57G Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1018">
            <span class="ignoreAaa">21. </span>
            Br. Roma                                    </a>
          </div>
          <div class="estDireccion">
            AV. A. Mejía - CL 57G Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="22 de 105 El servicio para en: CAI Roma y su direcci&oacute;n es AV. A. Mejía - CL 55A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1019">
            <span class="ignoreAaa">22. </span>
            CAI Roma                                    </a>
          </div>
          <div class="estDireccion">
            AV. A. Mejía - CL 55A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="23 de 105 El servicio para en: Br. Roma y su direcci&oacute;n es AV. 1 de Mayo - KR 79D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=930">
            <span class="ignoreAaa">23. </span>
            Br. Roma                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - KR 79D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="24 de 105 El servicio para en: Br. Catalina y su direcci&oacute;n es AV. 1 de Mayo - 51 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=932">
            <span class="ignoreAaa">24. </span>
            Br. Catalina                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - 51 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="25 de 105 El servicio para en: Br. Catalina y su direcci&oacute;n es AV. 1 de Mayo - CL 48A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=934">
            <span class="ignoreAaa">25. </span>
            Br. Catalina                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 48A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="26 de 105 El servicio para en: Br. Tocarema y su direcci&oacute;n es AV. 1 de Mayo - CL 44A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=936">
            <span class="ignoreAaa">26. </span>
            Br. Tocarema                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 44A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="27 de 105 El servicio para en: Urb. Pastrana y su direcci&oacute;n es AV. 1 de Mayo - CL 42F Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=938">
            <span class="ignoreAaa">27. </span>
            Urb. Pastrana                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 42F Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="28 de 105 El servicio para en: Br. Timiza y su direcci&oacute;n es AV. 1 de Mayo - CL 41G Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=940">
            <span class="ignoreAaa">28. </span>
            Br. Timiza                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41G Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="29 de 105 El servicio para en: Br. Timiza y su direcci&oacute;n es AV. 1 de Mayo - CL 41 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=942">
            <span class="ignoreAaa">29. </span>
            Br. Timiza                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="30 de 105 El servicio para en: Hsp. Occidente de Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 40B Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=944">
            <span class="ignoreAaa">30. </span>
            Hsp. Occidente de Kennedy                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 40B Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="31 de 105 El servicio para en: Br. Timiza y su direcci&oacute;n es AV. 1 de Mayo - CL 39C Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=946">
            <span class="ignoreAaa">31. </span>
            Br. Timiza                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 39C Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="32 de 105 El servicio para en: Br. Kennedy Supermanzana 6B y su direcci&oacute;n es Av. 1 de Mayo - CL 37 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7751">
            <span class="ignoreAaa">32. </span>
            Br. Kennedy Supermanzana 6B                                    </a>
          </div>
          <div class="estDireccion">
            Av. 1 de Mayo - CL 37 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="33 de 105 El servicio para en: Br. Provivienda Occidental y su direcci&oacute;n es AV. 1 de Mayo - CL 35A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=949">
            <span class="ignoreAaa">33. </span>
            Br. Provivienda Occidental                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 35A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="34 de 105 El servicio para en: Br. Hipotecho Occidental y su direcci&oacute;n es AV. Boyacá - CL 4 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1218">
            <span class="ignoreAaa">34. </span>
            Br. Hipotecho Occidental                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 4 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="35 de 105 El servicio para en: Pq. Mundo Aventura y su direcci&oacute;n es AV. Boyacá - CL 2A Bis"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1221">
            <span class="ignoreAaa">35. </span>
            Pq. Mundo Aventura                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 2A Bis                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="36 de 105 El servicio para en: Br. Triunfo de las Américas y su direcci&oacute;n es AV. Boyacá - CL 5A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1224">
            <span class="ignoreAaa">36. </span>
            Br. Triunfo de las Américas                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 5A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="37 de 105 El servicio para en: Avenida Américas y su direcci&oacute;n es AV. Boyacá - CL 7A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1227">
            <span class="ignoreAaa">37. </span>
            Avenida Américas                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 7A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="38 de 105 El servicio para en: Cooperativa de Sub-Oficiales y su direcci&oacute;n es AV. Boyacá - AC 8"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1230">
            <span class="ignoreAaa">38. </span>
            Cooperativa de Sub-Oficiales                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - AC 8                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="39 de 105 El servicio para en: Cooperativa de Sub-Oficiales y su direcci&oacute;n es AV. Boyacá - CL 9"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1233">
            <span class="ignoreAaa">39. </span>
            Cooperativa de Sub-Oficiales                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 9                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="40 de 105 El servicio para en: Avenida Alsacia y su direcci&oacute;n es AV. Boyacá - CL 11A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1236">
            <span class="ignoreAaa">40. </span>
            Avenida Alsacia                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 11A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="41 de 105 El servicio para en: Br. Villa Alsacia y su direcci&oacute;n es AV. Boyacá - CL 12A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1239">
            <span class="ignoreAaa">41. </span>
            Br. Villa Alsacia                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 12A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="42 de 105 El servicio para en: Av. Centenario y su direcci&oacute;n es AV. Boyacá - AV. Centenario"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1242">
            <span class="ignoreAaa">42. </span>
            Av. Centenario                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - AV. Centenario                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="43 de 105 El servicio para en: Br. Franco y su direcci&oacute;n es AV. Boyacá - AC 19"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1245">
            <span class="ignoreAaa">43. </span>
            Br. Franco                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - AC 19                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="44 de 105 El servicio para en: C.C. Montevideo Plaza y su direcci&oacute;n es AV. Boyacá - CL 21"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1247">
            <span class="ignoreAaa">44. </span>
            C.C. Montevideo Plaza                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 21                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="45 de 105 El servicio para en: Br. Esperanza Sur y su direcci&oacute;n es AV. Boyacá - CL 23"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1249">
            <span class="ignoreAaa">45. </span>
            Br. Esperanza Sur                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 23                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="46 de 105 El servicio para en: Urb. Carlos Lleras Restrepo y su direcci&oacute;n es Av. Esperanza - KR 71"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3061">
            <span class="ignoreAaa">46. </span>
            Urb. Carlos Lleras Restrepo                                    </a>
          </div>
          <div class="estDireccion">
            Av. Esperanza - KR 71                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="47 de 105 El servicio para en: Terminal de Transportes y su direcci&oacute;n es AV. Esperanza - KR 69D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1756">
            <span class="ignoreAaa">47. </span>
            Terminal de Transportes                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="48 de 105 El servicio para en: Col. Agustiniano Salitre y su direcci&oacute;n es AV. Esperanza - KR 69B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1757">
            <span class="ignoreAaa">48. </span>
            Col. Agustiniano Salitre                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="49 de 105 El servicio para en: C.C. Salitre Plaza y su direcci&oacute;n es AV. Esperanza - KR 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1758">
            <span class="ignoreAaa">49. </span>
            C.C. Salitre Plaza                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="50 de 105 El servicio para en: C.C. Salitre Plaza y su direcci&oacute;n es AV. Esperanza - KR 68A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1760">
            <span class="ignoreAaa">50. </span>
            C.C. Salitre Plaza                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="51 de 105 El servicio para en: Imprenta Nacional de Colombia y su direcci&oacute;n es AK 68 - AV. La Esperanza"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=649">
            <span class="ignoreAaa">51. </span>
            Imprenta Nacional de Colombia                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AV. La Esperanza                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="52 de 105 El servicio para en: Banco de la Republica Central de Efectivo y su direcci&oacute;n es AK 68 - AC 26"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=651">
            <span class="ignoreAaa">52. </span>
            Banco de la Republica Central de Efectivo                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 26                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="53 de 105 El servicio para en: Br. Salitre Greco y su direcci&oacute;n es AK 68 - CL 46"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=655">
            <span class="ignoreAaa">53. </span>
            Br. Salitre Greco                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 46                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="54 de 105 El servicio para en: Pq. Metropolitano Simón Bolívar y su direcci&oacute;n es AK 68 - CL 51"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=659">
            <span class="ignoreAaa">54. </span>
            Pq. Metropolitano Simón Bolívar                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 51                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="55 de 105 El servicio para en: Pq. Metropolitano Simón Bolívar y su direcci&oacute;n es AK 68 - AC 63"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=663">
            <span class="ignoreAaa">55. </span>
            Pq. Metropolitano Simón Bolívar                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 63                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="56 de 105 El servicio para en: Pq. El Salitre y su direcci&oacute;n es AK 68 - AC 63"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=667">
            <span class="ignoreAaa">56. </span>
            Pq. El Salitre                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 63                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="57 de 105 El servicio para en: Pq. Aquapark y su direcci&oacute;n es AK 68 - AC 66"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=671">
            <span class="ignoreAaa">57. </span>
            Pq. Aquapark                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 66                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="58 de 105 El servicio para en: Br. J.J. Vargas y su direcci&oacute;n es AK 68 - CL 67G"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=675">
            <span class="ignoreAaa">58. </span>
            Br. J.J. Vargas                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 67G                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="59 de 105 El servicio para en: Pq. Metrópolis y su direcci&oacute;n es AK 68 - CL 74A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=678">
            <span class="ignoreAaa">59. </span>
            Pq. Metrópolis                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 74A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="60 de 105 El servicio para en: C.C. Metrópolis y su direcci&oacute;n es AK 68 - CL 75A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=681">
            <span class="ignoreAaa">60. </span>
            C.C. Metrópolis                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 75A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="61 de 105 El servicio para en: Avenida Calle 80 y su direcci&oacute;n es AK 68 - CL 79D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=684">
            <span class="ignoreAaa">61. </span>
            Avenida Calle 80                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 79D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="62 de 105 El servicio para en: Br. Entreríos y su direcci&oacute;n es AK 68 - CL 90"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=687">
            <span class="ignoreAaa">62. </span>
            Br. Entreríos                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 90                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="63 de 105 El servicio para en: Cafam Floresta y su direcci&oacute;n es AK 68 - CL 98"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=690">
            <span class="ignoreAaa">63. </span>
            Cafam Floresta                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 98                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="64 de 105 El servicio para en: Br. Los Andes y su direcci&oacute;n es AC 100 - KR 66"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=28">
            <span class="ignoreAaa">64. </span>
            Br. Los Andes                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 66                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="65 de 105 El servicio para en: Br. Los Andes y su direcci&oacute;n es AC 100 - KR 64"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=31">
            <span class="ignoreAaa">65. </span>
            Br. Los Andes                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 64                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="66 de 105 El servicio para en: Estación Suba - Calle 100 y su direcci&oacute;n es AC 100 - KR 60 D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=34">
            <span class="ignoreAaa">66. </span>
            Estación Suba - Calle 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 60 D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="67 de 105 El servicio para en: C.C. Iserra 100 y su direcci&oacute;n es AC 100 - KR 54"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=37">
            <span class="ignoreAaa">67. </span>
            C.C. Iserra 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 54                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="68 de 105 El servicio para en: Br. La Castellana y su direcci&oacute;n es AC 100 - KR 49"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=40">
            <span class="ignoreAaa">68. </span>
            Br. La Castellana                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 49                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="69 de 105 El servicio para en: Centro Empresarial Calle 100 y su direcci&oacute;n es AC 100 - TV 21"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=43">
            <span class="ignoreAaa">69. </span>
            Centro Empresarial Calle 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - TV 21                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="70 de 105 El servicio para en: Br. Chicó Norte III Sector y su direcci&oacute;n es AC 100 - KR 17"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=46">
            <span class="ignoreAaa">70. </span>
            Br. Chicó Norte III Sector                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 17                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="71 de 105 El servicio para en: Colsanitas CL 100 y su direcci&oacute;n es AC 100 - KR 11B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=49">
            <span class="ignoreAaa">71. </span>
            Colsanitas CL 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 11B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="72 de 105 El servicio para en: Universidad Militar Nueva Granada y su direcci&oacute;n es AC 100 - KR 10"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=51">
            <span class="ignoreAaa">72. </span>
            Universidad Militar Nueva Granada                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 10                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="73 de 105 El servicio para en: Escuela de Caballería y su direcci&oacute;n es AK 7 - AC 100"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=764">
            <span class="ignoreAaa">73. </span>
            Escuela de Caballería                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 100                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="74 de 105 El servicio para en: Cantón Norte y su direcci&oacute;n es AK 7 - CL 104"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=766">
            <span class="ignoreAaa">74. </span>
            Cantón Norte                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 104                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="75 de 105 El servicio para en: Escuela de Caballería y su direcci&oacute;n es AK 7 - CL 108A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=770">
            <span class="ignoreAaa">75. </span>
            Escuela de Caballería                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 108A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="76 de 105 El servicio para en: Br. Santa Ana y su direcci&oacute;n es AK 7 - CL 110A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=774">
            <span class="ignoreAaa">76. </span>
            Br. Santa Ana                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 110A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="77 de 105 El servicio para en: C.C. Hacienda Santa Bárbara y su direcci&oacute;n es AK 7 - CL 114"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=778">
            <span class="ignoreAaa">77. </span>
            C.C. Hacienda Santa Bárbara                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 114                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="78 de 105 El servicio para en: Fundación Sagrado Corazón y su direcci&oacute;n es AK 7 - AC 116"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=782">
            <span class="ignoreAaa">78. </span>
            Fundación Sagrado Corazón                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 116                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="79 de 105 El servicio para en: Alcaldía de Usaquén y su direcci&oacute;n es AK 7 - CL 119"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=786">
            <span class="ignoreAaa">79. </span>
            Alcaldía de Usaquén                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 119                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="80 de 105 El servicio para en: C.C. Paseo Real y su direcci&oacute;n es AK 7 - CL 121"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=790">
            <span class="ignoreAaa">80. </span>
            C.C. Paseo Real                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 121                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="81 de 105 El servicio para en: Br. San Gabriel Norte II y su direcci&oacute;n es AK 7 - CL 126"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=794">
            <span class="ignoreAaa">81. </span>
            Br. San Gabriel Norte II                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 126                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="82 de 105 El servicio para en: Br. San Gabriel Norte y su direcci&oacute;n es AK 7 - AC 127"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=797">
            <span class="ignoreAaa">82. </span>
            Br. San Gabriel Norte                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 127                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="83 de 105 El servicio para en: Br. Ginebra II y su direcci&oacute;n es AK 7 - CL 127C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=800">
            <span class="ignoreAaa">83. </span>
            Br. Ginebra II                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 127C                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="84 de 105 El servicio para en: Br. Ginebra y su direcci&oacute;n es AK 7 - CL 130"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=803">
            <span class="ignoreAaa">84. </span>
            Br. Ginebra                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 130                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="85 de 105 El servicio para en: Br. Bosques de Medina y su direcci&oacute;n es AK 7 - CL 132"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=806">
            <span class="ignoreAaa">85. </span>
            Br. Bosques de Medina                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 132                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="86 de 105 El servicio para en: Br. Segundo Contador y su direcci&oacute;n es AK 7 - CL 135"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=809">
            <span class="ignoreAaa">86. </span>
            Br. Segundo Contador                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 135                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="87 de 105 El servicio para en: C.C. Palatino y su direcci&oacute;n es AK 7 - CL 140"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=812">
            <span class="ignoreAaa">87. </span>
            C.C. Palatino                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 140                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="88 de 105 El servicio para en: Br. Bosque de Pinos I y su direcci&oacute;n es AK 7 - CL 145"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=816">
            <span class="ignoreAaa">88. </span>
            Br. Bosque de Pinos I                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 145                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="89 de 105 El servicio para en: Colegio Pureza de María y su direcci&oacute;n es AK 7 - CL 147"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=818">
            <span class="ignoreAaa">89. </span>
            Colegio Pureza de María                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 147                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="90 de 105 El servicio para en: Colegio Grecolatino (Br. Bosque de Pinos III) y su direcci&oacute;n es AK 7 - CL 148"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=821">
            <span class="ignoreAaa">90. </span>
            Colegio Grecolatino (Br. Bosque de Pinos III)                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 148                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="91 de 105 El servicio para en: Br. Cedro Salazar y su direcci&oacute;n es AK 7 - CL 152"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=824">
            <span class="ignoreAaa">91. </span>
            Br. Cedro Salazar                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 152                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="92 de 105 El servicio para en: Br. Barrancas Perlas del Norte y su direcci&oacute;n es AC 153 - kr 7B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=5329">
            <span class="ignoreAaa">92. </span>
            Br. Barrancas Perlas del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AC 153 - kr 7B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="93 de 105 El servicio para en: Br. Barrancas Perlas del Norte y su direcci&oacute;n es AC 153 - 7F"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=5324">
            <span class="ignoreAaa">93. </span>
            Br. Barrancas Perlas del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AC 153 - 7F                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="94 de 105 El servicio para en: Br. Barrancas Kr 9 y su direcci&oacute;n es CL 155 - KR 9"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3242">
            <span class="ignoreAaa">94. </span>
            Br. Barrancas Kr 9                                    </a>
          </div>
          <div class="estDireccion">
            CL 155 - KR 9                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="95 de 105 El servicio para en: Br. La Liberia y su direcci&oacute;n es CL 153- KR12 C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8364">
            <span class="ignoreAaa">95. </span>
            Br. La Liberia                                    </a>
          </div>
          <div class="estDireccion">
            CL 153- KR12 C                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="96 de 105 El servicio para en: Br. La Liberia y su direcci&oacute;n es CL 153- KR14"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8365">
            <span class="ignoreAaa">96. </span>
            Br. La Liberia                                    </a>
          </div>
          <div class="estDireccion">
            CL 153- KR14                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="97 de 105 El servicio para en: Br. Villa Magdala y su direcci&oacute;n es AC 153 - KR 20"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3319">
            <span class="ignoreAaa">97. </span>
            Br. Villa Magdala                                    </a>
          </div>
          <div class="estDireccion">
            AC 153 - KR 20                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="98 de 105 El servicio para en: Estación Cardio Infantil y su direcci&oacute;n es Auto Norte - AC 161"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4462">
            <span class="ignoreAaa">98. </span>
            Estación Cardio Infantil                                    </a>
          </div>
          <div class="estDireccion">
            Auto Norte - AC 161                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="99 de 105 El servicio para en: Estación Toberín y su direcci&oacute;n es Auto Norte - CL 164"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7945">
            <span class="ignoreAaa">99. </span>
            Estación Toberín                                    </a>
          </div>
          <div class="estDireccion">
            Auto Norte - CL 164                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="100 de 105 El servicio para en: Calle 164 y su direcci&oacute;n es KR 21 - CL 164"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2279">
            <span class="ignoreAaa">100. </span>
            Calle 164                                    </a>
          </div>
          <div class="estDireccion">
            KR 21 - CL 164                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="101 de 105 El servicio para en: Br. Las Orquídeas y su direcci&oacute;n es KR 21 - CL 161A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2354">
            <span class="ignoreAaa">101. </span>
            Br. Las Orquídeas                                    </a>
          </div>
          <div class="estDireccion">
            KR 21 - CL 161A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="102 de 105 El servicio para en: Br. Estrella del Norte y su direcci&oacute;n es AC 161 - KR 19A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2185">
            <span class="ignoreAaa">102. </span>
            Br. Estrella del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AC 161 - KR 19A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="103 de 105 El servicio para en: Br. Estrella del Norte y su direcci&oacute;n es AK 19 - CL 160"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2184">
            <span class="ignoreAaa">103. </span>
            Br. Estrella del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AK 19 - CL 160                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="104 de 105 El servicio para en: Pquía. Santa María Magdalena y su direcci&oacute;n es AK 19 - CL 154"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2182">
            <span class="ignoreAaa">104. </span>
            Pquía. Santa María Magdalena                                    </a>
          </div>
          <div class="estDireccion">
            AK 19 - CL 154                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="105 de 105 El servicio para en: Pq. Público Las Margaritas y su direcci&oacute;n es AK 19 - CL 152"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1952">
            <span class="ignoreAaa">105. </span>
            Pq. Público Las Margaritas                                    </a>
          </div>
          <div class="estDireccion">
            AK 19 - CL 152                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
    </div>
    <div class="recorrido2">
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="1 de 95 El servicio para en: Estación Mazurén y su direcci&oacute;n es Auto Norte - CL 152"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=6792">
            <span class="ignoreAaa">1. </span>
            Estación Mazurén                                        </a>
          </div>
          <div class="estDireccion">
            Auto Norte - CL 152                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="2 de 95 El servicio para en: Br. Las Margaritas II Sector y su direcci&oacute;n es AC 153 - AK 19"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3313">
            <span class="ignoreAaa">2. </span>
            Br. Las Margaritas II Sector                                        </a>
          </div>
          <div class="estDireccion">
            AC 153 - AK 19                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="3 de 95 El servicio para en: Br.Parques de Lorena y su direcci&oacute;n es CL 153- KR12 C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8366">
            <span class="ignoreAaa">3. </span>
            Br.Parques de Lorena                                        </a>
          </div>
          <div class="estDireccion">
            CL 153- KR12 C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="4 de 95 El servicio para en: Br.Parques de Lorena y su direcci&oacute;n es CL 153- KR14 Bis"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8367">
            <span class="ignoreAaa">4. </span>
            Br.Parques de Lorena                                        </a>
          </div>
          <div class="estDireccion">
            CL 153- KR14 Bis                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="5 de 95 El servicio para en: Museo Francisco de Paula Santander y su direcci&oacute;n es AK 7 - CL 150"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=734">
            <span class="ignoreAaa">5. </span>
            Museo Francisco de Paula Santander                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 150                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="6 de 95 El servicio para en: C.C. Show Place y su direcci&oacute;n es AK 7 - CL 147"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=737">
            <span class="ignoreAaa">6. </span>
            C.C. Show Place                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 147                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="7 de 95 El servicio para en: Br. Cedro Narváez y su direcci&oacute;n es AK 7 - CL 144"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=740">
            <span class="ignoreAaa">7. </span>
            Br. Cedro Narváez                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 144                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="8 de 95 El servicio para en: C.C. Palatino y su direcci&oacute;n es AK 7 - CL 140"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=743">
            <span class="ignoreAaa">8. </span>
            C.C. Palatino                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 140                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="9 de 95 El servicio para en: Br. Segundo Contador y su direcci&oacute;n es AK 7 - CL 135"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=746">
            <span class="ignoreAaa">9. </span>
            Br. Segundo Contador                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 135                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="10 de 95 El servicio para en: Br. Ginebra y su direcci&oacute;n es AK 7 - AC 134"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=748">
            <span class="ignoreAaa">10. </span>
            Br. Ginebra                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 134                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="11 de 95 El servicio para en: Br. Bella Suiza y su direcci&oacute;n es AK 7 - CL 130"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=751">
            <span class="ignoreAaa">11. </span>
            Br. Bella Suiza                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 130                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="12 de 95 El servicio para en: Pq. Ginebra y su direcci&oacute;n es AK 7 - CL 127C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=754">
            <span class="ignoreAaa">12. </span>
            Pq. Ginebra                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 127C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="13 de 95 El servicio para en: Br. Bella Suiza y su direcci&oacute;n es AK 7 - CL 127A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=757">
            <span class="ignoreAaa">13. </span>
            Br. Bella Suiza                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 127A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="14 de 95 El servicio para en: Br. Santa Bárbara Oriental y su direcci&oacute;n es AK 7 - CL 124"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=760">
            <span class="ignoreAaa">14. </span>
            Br. Santa Bárbara Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 124                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="15 de 95 El servicio para en: Br. Santa Bárbara Oriental y su direcci&oacute;n es AK 7 - CL 123"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=763">
            <span class="ignoreAaa">15. </span>
            Br. Santa Bárbara Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 123                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="16 de 95 El servicio para en: Instituto Carlos Ardila Lülle y su direcci&oacute;n es AK 7 - CL 120"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=767">
            <span class="ignoreAaa">16. </span>
            Instituto Carlos Ardila Lülle                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 120                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="17 de 95 El servicio para en: Fundación Santa Fe de Bogotá y su direcci&oacute;n es AK 7 - CL 117"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=771">
            <span class="ignoreAaa">17. </span>
            Fundación Santa Fe de Bogotá                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 117                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="18 de 95 El servicio para en: C.C. Hacienda Santa Bárbara y su direcci&oacute;n es AK 7 - CL 114"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=775">
            <span class="ignoreAaa">18. </span>
            C.C. Hacienda Santa Bárbara                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 114                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="19 de 95 El servicio para en: Br. Santa Ana Occidental y su direcci&oacute;n es AK 7 - CL 110"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=779">
            <span class="ignoreAaa">19. </span>
            Br. Santa Ana Occidental                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 110                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="20 de 95 El servicio para en: Canal Molinos y su direcci&oacute;n es AK 7 - CL 107A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=783">
            <span class="ignoreAaa">20. </span>
            Canal Molinos                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 107A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="21 de 95 El servicio para en: Escuela de Caballería y su direcci&oacute;n es AK 7 - CL 106"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=787">
            <span class="ignoreAaa">21. </span>
            Escuela de Caballería                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 106                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="22 de 95 El servicio para en: Br. El Pedregal y su direcci&oacute;n es AK 7 - CL 102"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=791">
            <span class="ignoreAaa">22. </span>
            Br. El Pedregal                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 102                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="23 de 95 El servicio para en: Escuela de Infantería y su direcci&oacute;n es AC 100 - KR 8"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2">
            <span class="ignoreAaa">23. </span>
            Escuela de Infantería                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 8                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="24 de 95 El servicio para en: Urb. Conjunto de La 100 y su direcci&oacute;n es AC 100 - KR 8A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4">
            <span class="ignoreAaa">24. </span>
            Urb. Conjunto de La 100                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 8A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="25 de 95 El servicio para en: Escuela de Infantería y su direcci&oacute;n es AC 100 - KR 11A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=6">
            <span class="ignoreAaa">25. </span>
            Escuela de Infantería                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 11A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="26 de 95 El servicio para en: Br. Rincón del Chicó y su direcci&oacute;n es AC 100 - KR 11B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8">
            <span class="ignoreAaa">26. </span>
            Br. Rincón del Chicó                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 11B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="27 de 95 El servicio para en: Br. Chicó Navarra y su direcci&oacute;n es AC 100 - KR 16"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=9">
            <span class="ignoreAaa">27. </span>
            Br. Chicó Navarra                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 16                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="28 de 95 El servicio para en: Br. Santa Bibiana y su direcci&oacute;n es AC 100 - KR 19A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=10">
            <span class="ignoreAaa">28. </span>
            Br. Santa Bibiana                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 19A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="29 de 95 El servicio para en: Autopista Norte y su direcci&oacute;n es AC 100 - KR 21"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=11">
            <span class="ignoreAaa">29. </span>
            Autopista Norte                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 21                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="30 de 95 El servicio para en: Br. Estoril y su direcci&oacute;n es AC 100 - KR 47A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=14">
            <span class="ignoreAaa">30. </span>
            Br. Estoril                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 47A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="31 de 95 El servicio para en: C.C. Iserra 100 y su direcci&oacute;n es AC 100 - TV 55"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=17">
            <span class="ignoreAaa">31. </span>
            C.C. Iserra 100                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - TV 55                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="32 de 95 El servicio para en: Pq. Andes Norte y su direcci&oacute;n es AC 100 - KR 61"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=20">
            <span class="ignoreAaa">32. </span>
            Pq. Andes Norte                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 61                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="33 de 95 El servicio para en: Br. Julio Flórez y su direcci&oacute;n es AC 100 - KR 65"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=23">
            <span class="ignoreAaa">33. </span>
            Br. Julio Flórez                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 65                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="34 de 95 El servicio para en: Br. Los Andes y su direcci&oacute;n es AK 68 - CL 99"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=26">
            <span class="ignoreAaa">34. </span>
            Br. Los Andes                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 99                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="35 de 95 El servicio para en: Cafam Floresta y su direcci&oacute;n es AK 68 - CL 95"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=468">
            <span class="ignoreAaa">35. </span>
            Cafam Floresta                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 95                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="36 de 95 El servicio para en: Avenida Calle 80 y su direcci&oacute;n es AK 68 - AC 80"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=471">
            <span class="ignoreAaa">36. </span>
            Avenida Calle 80                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 80                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="37 de 95 El servicio para en: Éxito Calle 80 y su direcci&oacute;n es AK 68 - AC 80"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=474">
            <span class="ignoreAaa">37. </span>
            Éxito Calle 80                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 80                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="38 de 95 El servicio para en: C.C. Metrópolis y su direcci&oacute;n es AK 68 - CL 76A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=477">
            <span class="ignoreAaa">38. </span>
            C.C. Metrópolis                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 76A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="39 de 95 El servicio para en: Pq. Metrópolis y su direcci&oacute;n es AK 68 - AC 72"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=480">
            <span class="ignoreAaa">39. </span>
            Pq. Metrópolis                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 72                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="40 de 95 El servicio para en: Br. Bellavista Occidental y su direcci&oacute;n es AK 68 - CL 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=483">
            <span class="ignoreAaa">40. </span>
            Br. Bellavista Occidental                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 68B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="41 de 95 El servicio para en: Cruz Roja y su direcci&oacute;n es AK 68 - CL 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=487">
            <span class="ignoreAaa">41. </span>
            Cruz Roja                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 68B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="42 de 95 El servicio para en: Colegio Cafam y su direcci&oacute;n es AK 68 - CL 64C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=491">
            <span class="ignoreAaa">42. </span>
            Colegio Cafam                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 64C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="43 de 95 El servicio para en: Coliseo El Salitre y su direcci&oacute;n es AK 68 - CL 57"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=495">
            <span class="ignoreAaa">43. </span>
            Coliseo El Salitre                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 57                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="44 de 95 El servicio para en: Pq. Metropolitano Simón Bolívar y su direcci&oacute;n es AK 68 - CL 57"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=499">
            <span class="ignoreAaa">44. </span>
            Pq. Metropolitano Simón Bolívar                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 57                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="45 de 95 El servicio para en: Compensar y su direcci&oacute;n es AK 68 - CL 49A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=504">
            <span class="ignoreAaa">45. </span>
            Compensar                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 49A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="46 de 95 El servicio para en: AC 26 y su direcci&oacute;n es AK 68 - CL 44"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=506">
            <span class="ignoreAaa">46. </span>
            AC 26                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 44                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="47 de 95 El servicio para en: Bco. de la República Central de Efectivo y su direcci&oacute;n es AK 68 - AC 26"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=510">
            <span class="ignoreAaa">47. </span>
            Bco. de la República Central de Efectivo                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 26                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="48 de 95 El servicio para en: Imprenta Nacional de Colombia y su direcci&oacute;n es AV. Esperanza - KR 68A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1761">
            <span class="ignoreAaa">48. </span>
            Imprenta Nacional de Colombia                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="49 de 95 El servicio para en: C.C. Salitre Plaza y su direcci&oacute;n es AV. Esperanza - KR 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1752">
            <span class="ignoreAaa">49. </span>
            C.C. Salitre Plaza                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="50 de 95 El servicio para en: Maloka y su direcci&oacute;n es AV. Esperanza - KR 69"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1748">
            <span class="ignoreAaa">50. </span>
            Maloka                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="51 de 95 El servicio para en: Br. La Esperanza Norte y su direcci&oacute;n es AV. Esperanza - KR 69D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1735">
            <span class="ignoreAaa">51. </span>
            Br. La Esperanza Norte                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69D                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="52 de 95 El servicio para en: Avenida Esperanza y su direcci&oacute;n es AV. Boyacá - AV. Esperanza"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1105">
            <span class="ignoreAaa">52. </span>
            Avenida Esperanza                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - AV. Esperanza                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="53 de 95 El servicio para en: C.C. Los Tres Elefantes y su direcci&oacute;n es AV. Boyacá - CL 23"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1108">
            <span class="ignoreAaa">53. </span>
            C.C. Los Tres Elefantes                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 23                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="54 de 95 El servicio para en: C.C Montevideo Plaza y su direcci&oacute;n es AV. Boyacá - CL 22"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1111">
            <span class="ignoreAaa">54. </span>
            C.C Montevideo Plaza                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 22                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="55 de 95 El servicio para en: Avenida Calle 17 y su direcci&oacute;n es AV. Boyacá - CL 17"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1114">
            <span class="ignoreAaa">55. </span>
            Avenida Calle 17                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 17                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="56 de 95 El servicio para en: Br. Interindustrial y su direcci&oacute;n es AV. Boyacá - AV. Centenario"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1117">
            <span class="ignoreAaa">56. </span>
            Br. Interindustrial                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - AV. Centenario                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="57 de 95 El servicio para en: Br. Nuevo Techo y su direcci&oacute;n es AV. Boyacá - CL 12 Bis"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1120">
            <span class="ignoreAaa">57. </span>
            Br. Nuevo Techo                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 12 Bis                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="58 de 95 El servicio para en: Avenida Alsacia y su direcci&oacute;n es AV. Boyacá - CL 11B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1123">
            <span class="ignoreAaa">58. </span>
            Avenida Alsacia                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 11B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="59 de 95 El servicio para en: Cooperativa de Sub-Oficiales y su direcci&oacute;n es AV. Boyacá - CL 10A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1126">
            <span class="ignoreAaa">59. </span>
            Cooperativa de Sub-Oficiales                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 10A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="60 de 95 El servicio para en: Bavaria y su direcci&oacute;n es AV. Boyacá - CL 8A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1129">
            <span class="ignoreAaa">60. </span>
            Bavaria                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 8A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="61 de 95 El servicio para en: Avenida Américas y su direcci&oacute;n es AV. Boyacá - CL 6D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1132">
            <span class="ignoreAaa">61. </span>
            Avenida Américas                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 6D                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="62 de 95 El servicio para en: Br. Las Américas Occidental y su direcci&oacute;n es AV. Boyacá - CL 4"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1135">
            <span class="ignoreAaa">62. </span>
            Br. Las Américas Occidental                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 4                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="63 de 95 El servicio para en: Pq. Mundo Aventura y su direcci&oacute;n es AV. Boyacá - CL 2A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1138">
            <span class="ignoreAaa">63. </span>
            Pq. Mundo Aventura                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 2A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="64 de 95 El servicio para en: Br. Ciudad Kennedy Oriental y su direcci&oacute;n es AV. 1 de Mayo - CL 35 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=908">
            <span class="ignoreAaa">64. </span>
            Br. Ciudad Kennedy Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 35 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="65 de 95 El servicio para en: CAI Oneida y su direcci&oacute;n es AV. 1 de Mayo - CL 35B Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=910">
            <span class="ignoreAaa">65. </span>
            CAI Oneida                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 35B Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="66 de 95 El servicio para en: Br. Ciudad Kennedy Oriental y su direcci&oacute;n es AV. 1 de Mayo - CL 38 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=912">
            <span class="ignoreAaa">66. </span>
            Br. Ciudad Kennedy Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 38 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="67 de 95 El servicio para en: Hsp. Occidente de Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 40B Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=914">
            <span class="ignoreAaa">67. </span>
            Hsp. Occidente de Kennedy                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 40B Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="68 de 95 El servicio para en: Br. Ciudad Kennedy Central y su direcci&oacute;n es AV. 1 de Mayo - CL 41 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=916">
            <span class="ignoreAaa">68. </span>
            Br. Ciudad Kennedy Central                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="69 de 95 El servicio para en: Urb. Ciudad Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 41 G Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=918">
            <span class="ignoreAaa">69. </span>
            Urb. Ciudad Kennedy                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41 G Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="70 de 95 El servicio para en: Br. Ciudad Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 42C Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=920">
            <span class="ignoreAaa">70. </span>
            Br. Ciudad Kennedy                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 42C Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="71 de 95 El servicio para en: Colegio Giraldilla y su direcci&oacute;n es AV. 1 de Mayo - CL 45 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=922">
            <span class="ignoreAaa">71. </span>
            Colegio Giraldilla                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 45 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="72 de 95 El servicio para en: Br. Pastrana y su direcci&oacute;n es AV. 1 de Mayo - CL 50 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=924">
            <span class="ignoreAaa">72. </span>
            Br. Pastrana                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 50 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="73 de 95 El servicio para en: Br. Casablanca y su direcci&oacute;n es AV. 1 de Mayo - CL 50 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=926">
            <span class="ignoreAaa">73. </span>
            Br. Casablanca                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 50 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="74 de 95 El servicio para en: Br. Casablanca y su direcci&oacute;n es AV. 1 de Mayo - AV. A. Mejía"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=928">
            <span class="ignoreAaa">74. </span>
            Br. Casablanca                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - AV. A. Mej�a                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="75 de 95 El servicio para en: Br. Class y su direcci&oacute;n es AV. A. Mejía  - CL 57 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1005">
            <span class="ignoreAaa">75. </span>
            Br. Class                                        </a>
          </div>
          <div class="estDireccion">
            AV. A. Mej�a  - CL 57 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="76 de 95 El servicio para en: Br. Class y su direcci&oacute;n es AV. A. Mejía - CL 57D Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1007">
            <span class="ignoreAaa">76. </span>
            Br. Class                                        </a>
          </div>
          <div class="estDireccion">
            AV. A. Mej�a - CL 57D Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="77 de 95 El servicio para en: Urb. Clarelandia y su direcci&oacute;n es AV. Bosa - KR 80B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8274">
            <span class="ignoreAaa">77. </span>
            Urb. Clarelandia                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="78 de 95 El servicio para en: Colegio Claretiano y su direcci&oacute;n es AV. Bosa - KR 80J"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8275">
            <span class="ignoreAaa">78. </span>
            Colegio Claretiano                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80J                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="79 de 95 El servicio para en: Br. Argelia II y su direcci&oacute;n es AV. Bosa - KR 81A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8276">
            <span class="ignoreAaa">79. </span>
            Br. Argelia II                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 81A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="80 de 95 El servicio para en: La Paz Bosa y su direcci&oacute;n es AV. Bosa - KR 82I"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8277">
            <span class="ignoreAaa">80. </span>
            La Paz Bosa                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 82I                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="81 de 95 El servicio para en: Br. La Paz y su direcci&oacute;n es AV. C. de Cali - CL 61 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3696">
            <span class="ignoreAaa">81. </span>
            Br. La Paz                                        </a>
          </div>
          <div class="estDireccion">
            AV. C. de Cali - CL 61 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="82 de 95 El servicio para en: Br. Villa Magda y su direcci&oacute;n es CL 62 Sur - KR 86G"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1653">
            <span class="ignoreAaa">82. </span>
            Br. Villa Magda                                        </a>
          </div>
          <div class="estDireccion">
            CL 62 Sur - KR 86G                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="83 de 95 El servicio para en: Desarrollo Bosa Nova II Sector y su direcci&oacute;n es KR 87C - CL 61A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1654">
            <span class="ignoreAaa">83. </span>
            Desarrollo Bosa Nova II Sector                                        </a>
          </div>
          <div class="estDireccion">
            KR 87C - CL 61A Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="84 de 95 El servicio para en: Br. Villa Nora y su direcci&oacute;n es CL 59C Sur - KR 87F"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1655">
            <span class="ignoreAaa">84. </span>
            Br. Villa Nora                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87F                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="85 de 95 El servicio para en: Br. El Libertador II y su direcci&oacute;n es CL 59C Sur - KR 87I"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1656">
            <span class="ignoreAaa">85. </span>
            Br. El Libertador II                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87I                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="86 de 95 El servicio para en: Br. La Libertad y su direcci&oacute;n es CL 59C Sur - KR 88H"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1657">
            <span class="ignoreAaa">86. </span>
            Br. La Libertad                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 88H                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="87 de 95 El servicio para en: Br. La Libertad y su direcci&oacute;n es CL 59C Sur - KR 89A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1658">
            <span class="ignoreAaa">87. </span>
            Br. La Libertad                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 89A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="88 de 95 El servicio para en: Br. Las Margaritas III y su direcci&oacute;n es CL 63 Sur - KR 91"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8049">
            <span class="ignoreAaa">88. </span>
            Br. Las Margaritas III                                        </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 91                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="89 de 95 El servicio para en: Br. Las Margaritas y su direcci&oacute;n es CL 63 Sur - KR 93C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8050">
            <span class="ignoreAaa">89. </span>
            Br. Las Margaritas                                        </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 93C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="90 de 95 El servicio para en: Br. Santiago de Atalayas y su direcci&oacute;n es CL 63 Sur - KR 97 B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1662">
            <span class="ignoreAaa">90. </span>
            Br. Santiago de Atalayas                                        </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 97 B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="91 de 95 El servicio para en: Br. San Bernardino XVI y su direcci&oacute;n es KR 98B - CL 65 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1806">
            <span class="ignoreAaa">91. </span>
            Br. San Bernardino XVI                                        </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 65 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="92 de 95 El servicio para en: Br. San Bernardino y su direcci&oacute;n es KR 98B - CL 69 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1850">
            <span class="ignoreAaa">92. </span>
            Br. San Bernardino                                        </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 69 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="93 de 95 El servicio para en: Ciudadela El Recreo y su direcci&oacute;n es KR 97C - CL 71 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1851">
            <span class="ignoreAaa">93. </span>
            Ciudadela El Recreo                                        </a>
          </div>
          <div class="estDireccion">
            KR 97C - CL 71 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="94 de 95 El servicio para en: San Bernardino y su direcci&oacute;n es KR 97C - CL 72 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8368">
            <span class="ignoreAaa">94. </span>
            San Bernardino                                        </a>
          </div>
          <div class="estDireccion">
            KR 97C - CL 72 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="95 de 95 El servicio para en: Br. San Bernardino XIX y su direcci&oacute;n es KR 95A - CL 74 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7796">
            <span class="ignoreAaa">95. </span>
            Br. San Bernardino XIX                                        </a>
          </div>
          <div class="estDireccion">
            KR 95A - CL 74 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
    </div>
    <script type="text/javascript">
      $(document).ready(function () {
          $(".recorrido2").each(function () {
              $(this).hide();
          });
          $(".checkSentido").click(function () {
              if ($(this).val() == "1") {
                  $(".recorrido1").each(function () {
                      $(this).show();
                  });
                  $(".recorrido2").each(function () {
                      $(this).hide();
                  });
                  $("#textoZonaOrigen").text("Usaqu\u00e9n");
                  $("#textoZonaDestino").text("Bosa");
              }
              if ($(this).val() == "2") {
                  $(".recorrido1").each(function () {
                      $(this).hide();
                  });
                  $(".recorrido2").each(function () {
                      $(this).show();
                  });
                  $("#textoZonaOrigen").text("Bosa");
                  $("#textoZonaDestino").text("Usaqu\u00e9n");
              }
          });
      });
    </script>
  </div>
  <div class="detalleServicio detalleServicioZonal">
    <div class="titleDetalleServicio">
      <h5
        class="titleDetalleServicio">Detalles del Servicio</h5>
    </div>
    <div class="horarioFuncionamiento">
      <span class="fa fa-clock"><span>Horario de Funcionamiento</span></span>
      <p title="Lunes a S&aacute;bado 04:00 AM - 11:00 PM" class="label label-horario">L-S            | 04:00 AM            - 11:00 PM</p>
      &nbsp;
      <p title="Domingo y Festivo 05:00 AM - 10:00 PM" class="label label-horario">D-F            | 05:00 AM            - 10:00 PM</p>
      &nbsp;                
    </div>
    <div class="infoOrigenDestino">
      <div class="estOrigen">
        <span class="fa fa-circle-blank"></span>
        <span title="Zona Origen Usaqu&eacute;n">
        <strong>Zona Origen: </strong>
        </span>
        <span id="textoZonaOrigen">Usaqu&eacute;n</span>
      </div>
      <div class="estDestino">
        <span class="fa fa-circle"></span>
        <span title="Zona Destino Bosa">
        <strong>Zona Destino: </strong>
        </span>
        <span id="textoZonaDestino">Bosa</span>
      </div>
    </div>
    <div class="ConttipoRuta">
      <span class="labeltipoRuta"
        title="Tipo de ruta Urbanas">Tipo de ruta                        </span>
      <span
        class="nombretipoRutaInfo">Urbanas</span>
    </div>
    <div class="fechas_pub_mod">
      <span class="fa fa-calendar"></span>
      <span class="compartirRedes">Fecha de publicaci&oacute;n:</span>
      <span>13/01/2018</span>
      <br>
      <span class="fa fa-calendar"></span>
      <span class="compartirRedes">&Uacuteltima actualizaci&oacute;n  :</span>
      <span>01/09/2021</span>
    </div>
    <div class="container_visitas">
      <span class="fa fa-group"></span><span class="compartirRedes">N&uacute;mero de visitas: </span><span>76941</span>                
    </div>
    <div class="compartirRedes compartirRedesZonal">
      <span>Compartir ruta:</span>
      <a title="Compartir ruta Toberín - Metrovivienda en facebook"
        href="http://www.facebook.com/share.php?u=https%253A%252F%252Fwww.transmilenio.gov.co%253A443%252Floader.php%253FlServicio%253DRutas%2526lTipo%253Dbusqueda%2526lFuncion%253DrutaZonal%2526idRuta%253D229%2526tipoRuta%253D8"
        onClick="window.open(this.href, this.target, 'width=550,height=420');
        return false;"
        target="popup">
      <span
        title="Compartir ruta Toberín - Metrovivienda en facebook"
        class="fa fa-facebook fa-2x"></span>
      </a>
      <a title="Compartir ruta Toberín - Metrovivienda  en twitter"
        href="http://twitter.com/intent/tweet?text=Z8+Tober%C3%ADn+-+Metr...+https%253A%252F%252Fwww.transmilenio.gov.co%253A443%252Floader.php%253FlServicio%253DRutas%2526lTipo%253Dbusqueda%2526lFuncion%253DrutaZonal%2526idRuta%253D229%2526tipoRuta%253D8"
        target="popup"
        onclick="window.open(this.href, this.target, 'width=550,height=420');
        return false;"
        title="Compartir en Twitter">
      <span
        title="Compartir ruta Toberín - Metrovivienda  en twitter"
        class="fa fa-twitter fa-2x"></span>
      </a>
      <!--aqui estoy-->
      <a href='https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=enviaramgRutas&amp;idRuta=229&amp;tipoRuta=8'
        title="Enviar por correo electronico Toberín - Metrovivienda"
        onclick="window.open(this.href, 'Plantillas', 'width=580,height=300,resizable=yes,scrollbars=yes,locationbar=yes,left=100, top=50');
        return false;"
        class="">
      <span title="Enviar por correo electronico Toberín - Metrovivienda"
        class="fa fa-envelope fa-2x"></span>
      </a>
      <a href="whatsapp://send?text=https%253A%252F%252Fwww.transmilenio.gov.co%253A443%252Floader.php%253FlServicio%253DRutas%2526lTipo%253Dbusqueda%2526lFuncion%253DrutaZonal%2526idRuta%253D229%2526tipoRuta%253D8"
        data-action="share/whatsapp/share" target="_blank" class="whatsaap-movil"><span
        class="fa fa-whatsapp fa-2x"></span></a>
    </div>
  </div>
</div>
<div class="contentCaracteristicasRutaTab" id="contentCaracteristicasRutaTab">
  <div class="contEsquemaRutaZonal">
    <p class="titleEuqema">Esquema de la ruta</p>
    <p class="infoEsquemaRuta">San Cristóbal Nte, Toberín, Las Margaritas, Las Orquídeas, Cedro Salazar, Las Acacias, Ginebra, Bella Suiza, Los Alpes, Santa Bárbara Oriental, Cantón Norte, Pasadena, La Castellana, Las Florestas, Los Andes, Metrópolis, Pq. Popular Salitre, Bosque Popular, Pq. Simón Bolívar, El Salitre, Capellanía, Terminal de Transporte, Villa Alsacia, Interindustrial, Bavaria, Ciudad Kennedy, Casablaca, Timiza, Roma, Bosa, Jiménez de Quesada, Bosa Nova, Las Margaritas, Chicó Sur y San Bernardino.</p>
  </div>
  <div class="contLstAvenidas">
    <p class="parrafoAvenidas">
      <span class="fa fa-map-marker" title="Avenidas Principales"></span>
      Avenidas Principales:
      Avenida 1&deg; de Mayo, Avenida Boyac&aacute;, Avenida Carrera 68, Avenida Calle 100, Carrera 7                
    </p>
  </div>
  <div class="contOperadores">
    <p class="parrafoOperadores">
      <span class="icon-operadores" title="Operadores de la Ruta"></span>
      Operadores de la Ruta:
      CONSORCIO EXPRESS S.A.S. y EMPRESA DE TRANSPORTE INTEGRADO DE BOGOT&Aacute; - ETIB S.A.S.                
    </p>
  </div>
  <div class="contEsquemaRutaZonal">
    <p class="titleEsquema">Tabla de Ruta</p>
    <div class="infoTablaRuta">
      <p><strong>Cuando el bus va hacia Tober&iacute;n</strong></p>
      <div class="tablaruta">
        <table align="left" border="0.5" cellpadding="1" cellspacing="1" style="width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #e5ebbd;"><strong>Tober&iacute;n</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 63S</td>
              <td class="tablaRutaParada">Bosa</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. 1&deg;/Mayo</td>
              <td class="tablaRutaParada">Hsp. Kennedy</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. Boyac&aacute;</td>
              <td class="tablaRutaParada">Ciudad Salitre</td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 68</td>
              <td class="tablaRutaParada">Metr&oacute;polis</td>
            </tr>
          </tbody>
        </table>
        <table align="left" border="0" cellpadding="1" cellspacing="1" style="margin-left:15px; width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #e5ebbd;"><strong>Tober&iacute;n</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AC 100</td>
              <td class="tablaRutaParada">C.C. Iserra</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AK 7</td>
              <td class="tablaRutaParada">Cant&oacute;n Norte</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 147</td>
              <td class="tablaRutaParada">Cedro Salazar</td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 19</td>
              <td class="tablaRutaParada">El Tober&iacute;n</td>
            </tr>
          </tbody>
        </table>
      </div>
      <p><strong>Cuando el bus va hacia Metrovivienda</strong></p>
      <div class="tablaruta">
        <table align="left" border="0.5" cellpadding="1" cellspacing="1" style="width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #bdd9ea;"><strong>Metrovivienda</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 19</td>
              <td class="tablaRutaParada">Las Margaritas</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 147</td>
              <td class="tablaRutaParada">Los Caobos</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AK 7</td>
              <td class="tablaRutaParada">Cant&oacute;n Norte</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AC 100</td>
              <td class="tablaRutaParada">C.C, Iserra</td>
            </tr>
          </tbody>
        </table>
        <table align="left" border="0" cellpadding="1" cellspacing="1" style="margin-left:15px; width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #bdd9ea;"><strong>Metrovivienda</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 68</td>
              <td class="tablaRutaParada">Pq. Sim&oacute;n Bol&iacute;var</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. Boyac&aacute;</td>
              <td class="tablaRutaParada">Villa Alsacia</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. 1&deg;/Mayo</td>
              <td class="tablaRutaParada">Casablanca</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 63 S</td>
              <td class="tablaRutaParada">El Recreo</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
  <div class="contDescargas">
    <p class="titleDescargas"><img class="downPlegable"
      src="info/transmilenio/mod/Rutas/img/nubeDownload.png"/>  Descargas                </p>
    <div>
      <ul class="download-list">
        <!-- <a href="" target="_blank" class="linkMapaRuta" title=""></a> -->
        <li>
          <a href="info/transmilenio/media/MapaRuta229.jpg"
            class="linkMapaRuta"
            title="Mapa de la ruta Z8"
            target="_blank">Mapa de la ruta Z8</a>
        </li>
        <!-- <a href="" target="_blank" class="linkPuntoParada" title="" ></a>-->
        <li>
          <a href="info/transmilenio/media/ParadasRuta229.jpg"
            class="linkPuntoParada"
            title="Puntos de parada Z8"
            target="_blank"> Puntos de parada Z8</a>
        </li>
        <li>
          <a href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=descargaPlegable&amp;idRuta=229&amp;ext=pdf" class="linkPlegableRuta"
            title="Plegable de la ruta Z8"
            target="_blank">Plegable de la ruta Z8</a>
        </li>
      </ul>
    </div>
  </div>
  <div class="contEnlacesInteres">
    <p class="titleEnlacesInteres">Enlaces de Inter&eacute;s</p>
    <div class="infoEnlacesInteres">
      <a target="_blank" href="https://redrecarga.rbsas.co/personalizacion"
        title="Consulta los puntos de personalizaci&oacute;n de la tarjeta tu llave"
        class="linkLlavePer">Consulta los puntos de personalizaci&oacute;n de la tarjeta tu llave</a>
      <a target="_blank" href="https://www.tullaveplus.gov.co/web/guest/puntos-de-recarga"
        title="Consulta los puntos de recarga de la tarjeta tu llave"
        class="linkLlaveRec">Consulta los puntos de recarga de la tarjeta tu llave</a>
    </div>
  </div>
</div>
```

<ul class="modPath breadcrumb" id="ocult">
  <li>Usted est&aacute; en: <a href="/" title="Inicio">Inicio</a></li>
  <li><a href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda"
    title="Buscador de rutas">Buscador de rutas</a>
  </li>
  <li>Z8</li>
</ul>
<h3 class="focus">Informaci&oacute;n Ruta Urbanas Z8</h3>
<div class="titleBusq" title="Resultados de B&uacute;squeda"></div>
<div class="containerDescripcion">
  <div class="imgDescRutaZonal"></div>
  <div class="descripcionRutaZonal">
    <p class="parafoDescripcion">Entra a operación la ruta del Servicio Urbano Z8 Auto Norte Est. Terminal - Metrovivienda. Esta ruta pertenece a las zonas Usaquén y Bosa.</p>
  </div>
</div>
<div class="infoRutaCodigo">
  <div class="containerCodigo">
    <div class="codigoRuta">Z8</div>
    <div class="backCodigo"
      style="background: #00608B; width: 100%; height:10px"></div>
  </div>
  <div class="containerInfoListRuta">
    <h4 class="rutaEstacionesNombre">
      Toberín - Metrovivienda                
    </h4>
  </div>
</div>
<br><br>
<div class="tabOpciones">
  <h5 id="recorridoRutaTab"
    class="recorridoRutaTab rutaTabSel">Recorrido</h5>
  <h5 id="caracteristicasRutaTab"
    class="caracteristicasRutaTab">Caracter&iacute;sticas</h5>
</div>
<div class="contentRecorridoRutaTab" id="contentRecorridoRutaTab">
  <div class="convenciones convencionesZonal">
    <h5 class="titleConvenciones">Convenciones</h5>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="label labelConvencion">L-S</span>
        <span class="nombreConvencion">Lunes a S&aacute;bado</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">D-F</span>
        <span class="nombreConvencion">Domingo y Festivo</span>
      </div>
    </div>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="label labelConvencion">CL</span>
        <span class="nombreConvencion">Calle</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">KR</span>
        <span class="nombreConvencion">Carrera</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">AV</span>
        <span class="nombreConvencion">Avenida</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">AC</span>
        <span class="nombreConvencion">Avenida Calle</span>
      </div>
    </div>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="label labelConvencion">AK</span>
        <span class="nombreConvencion">Avenida Carrera</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">DG</span>
        <span class="nombreConvencion">Diagonal</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">TV</span>
        <span class="nombreConvencion">Transversal</span>
      </div>
      <div class="contentConvencion">
        <span class="label labelConvencion">Br.</span>
        <span class="nombreConvencion">Barrio</span>
      </div>
    </div>
    <div class="groupConvencion">
      <div class="contentConvencion">
        <span class="icon-stack icon-lg">
        <img class="iconConv" src="info/transmilenio/mod/Rutas/img/iconConv.png">
        </span>
        <span class="nombreConvencion">Paradero</span>
      </div>
      <div class="contentConvencion">
        <span class="icon-stack icon-lg">
        <img class="iconConv"
          src="info/transmilenio/mod/Rutas/img/multipleA.jpg"
          alt="M&oacute;dulo de paradero m&uacute;ltiple">
        </span>
        <span class="nombreConvencion">M&oacute;dulo de paradero m&uacute;ltiple</span>
        <img id="imgAyuda" alt="Ayuda para este campo" src="librerias/media/img/help.png">
      </div>
    </div>
  </div>
  <script type="text/javascript">
    $(document).ready(function () {
        $("#imgAyuda").click(function () {
            let message = `<p>&Eacute;ste es un paradero m&uacute;ltiple, compuesto por varios m&oacute;dulos, si desea saber en que m&oacute;dulo realiza la parada el servicio, visualice el recuadro azul al rededor de la letra correspondiente.</p>
    `;
            nxModal({messageText: message, alertType: "info"});
        });
    });
  </script>
  <div class="recorrido">
    <div class="titleRecorrido">
      <h5>Recorrido :</h5>
    </div>
    <input type="radio" name="sentidoRuta" id="checkSentido1"
      class="checkSentido" value="1"
      checked="" title="Toberín"/>
    <label for="checkSentido1" class="labelCheckSentido"
      title="Toberín">Toberín</label>
    <br>
    <input type="radio" name="sentidoRuta" id="checkSentido2"
      class="checkSentido" value="2"
      title="Metrovivienda"/>
    <label for="checkSentido2" class="labelCheckSentido"
      title="Metrovivienda">Metrovivienda</label>
    <br>
    <div class="recorrido1">
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="1 de 105 El servicio para en: Br. San Bernardino XIX y su direcci&oacute;n es KR 95A - CL 75A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4050">
            <span class="ignoreAaa">1. </span>
            Br. San Bernardino XIX                                    </a>
          </div>
          <div class="estDireccion">
            KR 95A - CL 75A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="2 de 105 El servicio para en: Br. Ciudadela El Recreo y su direcci&oacute;n es KR 97C - CL 71 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1826">
            <span class="ignoreAaa">2. </span>
            Br. Ciudadela El Recreo                                    </a>
          </div>
          <div class="estDireccion">
            KR 97C - CL 71 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="3 de 105 El servicio para en: Br. Ciudadela El Recreo y su direcci&oacute;n es KR 98B - CL 69 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1809">
            <span class="ignoreAaa">3. </span>
            Br. Ciudadela El Recreo                                    </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 69 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="4 de 105 El servicio para en: Br. Santiago de Atalayas y su direcci&oacute;n es KR 98B - CL 65 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1810">
            <span class="ignoreAaa">4. </span>
            Br. Santiago de Atalayas                                    </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 65 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="5 de 105 El servicio para en: Parque Público El Recreo y su direcci&oacute;n es CL 63 Sur - KR 95"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1673">
            <span class="ignoreAaa">5. </span>
            Parque Público El Recreo                                    </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 95                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="6 de 105 El servicio para en: Desarrollo Las Margaritas y su direcci&oacute;n es CL 63 Sur - KR 91"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7987">
            <span class="ignoreAaa">6. </span>
            Desarrollo Las Margaritas                                    </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 91                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="7 de 105 El servicio para en: Br. San Bernardino II y su direcci&oacute;n es KR 89 Bis A - CL 62A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1676">
            <span class="ignoreAaa">7. </span>
            Br. San Bernardino II                                    </a>
          </div>
          <div class="estDireccion">
            KR 89 Bis A - CL 62A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="8 de 105 El servicio para en: Colegio Santiago de las Atalayas y su direcci&oacute;n es AK 89B - CL 59C Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8045">
            <span class="ignoreAaa">8. </span>
            Colegio Santiago de las Atalayas                                    </a>
          </div>
          <div class="estDireccion">
            AK 89B - CL 59C Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="9 de 105 El servicio para en: Colegio Santiago de las Atalayas y su direcci&oacute;n es CL 59C Sur - KR 89A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1677">
            <span class="ignoreAaa">9. </span>
            Colegio Santiago de las Atalayas                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 89A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="10 de 105 El servicio para en: Br. La Libertad y su direcci&oacute;n es CL 59C Sur - KR 88H"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1678">
            <span class="ignoreAaa">10. </span>
            Br. La Libertad                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 88H                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="11 de 105 El servicio para en: Br. La Fontana I y II y su direcci&oacute;n es CL 59C Sur - KR 87M"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1679">
            <span class="ignoreAaa">11. </span>
            Br. La Fontana I y II                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87M                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="12 de 105 El servicio para en: Br. Bosa Nova El Porvenir y su direcci&oacute;n es CL 59C Sur - KR 87D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1680">
            <span class="ignoreAaa">12. </span>
            Br. Bosa Nova El Porvenir                                    </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="13 de 105 El servicio para en: Br. Bosa Nova El Porvenir y su direcci&oacute;n es KR 87C - CL 60 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1681">
            <span class="ignoreAaa">13. </span>
            Br. Bosa Nova El Porvenir                                    </a>
          </div>
          <div class="estDireccion">
            KR 87C - CL 60 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="14 de 105 El servicio para en: Br. Bosa Nova y su direcci&oacute;n es CL 62 Sur - KR 86B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1682">
            <span class="ignoreAaa">14. </span>
            Br. Bosa Nova                                    </a>
          </div>
          <div class="estDireccion">
            CL 62 Sur - KR 86B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="15 de 105 El servicio para en: Br. La Paz y su direcci&oacute;n es AV. C. de Cali - CL 61A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4365">
            <span class="ignoreAaa">15. </span>
            Br. La Paz                                    </a>
          </div>
          <div class="estDireccion">
            AV. C. de Cali - CL 61A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="16 de 105 El servicio para en: La Paz Bosa y su direcci&oacute;n es AV. Bosa - KR 82I"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8271">
            <span class="ignoreAaa">16. </span>
            La Paz Bosa                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 82I                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="17 de 105 El servicio para en: Br. Argelia II y su direcci&oacute;n es AV. Bosa - KR 81C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8272">
            <span class="ignoreAaa">17. </span>
            Br. Argelia II                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 81C                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="18 de 105 El servicio para en: Colegio Claretiano y su direcci&oacute;n es AV. Bosa - KR 80H"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8273">
            <span class="ignoreAaa">18. </span>
            Colegio Claretiano                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80H                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="19 de 105 El servicio para en: Urb. Clarelandia y su direcci&oacute;n es AV. Bosa - KR 80B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8218">
            <span class="ignoreAaa">19. </span>
            Urb. Clarelandia                                    </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="20 de 105 El servicio para en: Br. José Antonio Galán y su direcci&oacute;n es AV. A. Mejía - CL 58IBis Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1016">
            <span class="ignoreAaa">20. </span>
            Br. José Antonio Galán                                    </a>
          </div>
          <div class="estDireccion">
            AV. A. Mejía - CL 58IBis Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="21 de 105 El servicio para en: Br. Roma y su direcci&oacute;n es AV. A. Mejía - CL 57G Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1018">
            <span class="ignoreAaa">21. </span>
            Br. Roma                                    </a>
          </div>
          <div class="estDireccion">
            AV. A. Mejía - CL 57G Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="22 de 105 El servicio para en: CAI Roma y su direcci&oacute;n es AV. A. Mejía - CL 55A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1019">
            <span class="ignoreAaa">22. </span>
            CAI Roma                                    </a>
          </div>
          <div class="estDireccion">
            AV. A. Mejía - CL 55A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="23 de 105 El servicio para en: Br. Roma y su direcci&oacute;n es AV. 1 de Mayo - KR 79D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=930">
            <span class="ignoreAaa">23. </span>
            Br. Roma                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - KR 79D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="24 de 105 El servicio para en: Br. Catalina y su direcci&oacute;n es AV. 1 de Mayo - 51 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=932">
            <span class="ignoreAaa">24. </span>
            Br. Catalina                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - 51 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="25 de 105 El servicio para en: Br. Catalina y su direcci&oacute;n es AV. 1 de Mayo - CL 48A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=934">
            <span class="ignoreAaa">25. </span>
            Br. Catalina                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 48A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="26 de 105 El servicio para en: Br. Tocarema y su direcci&oacute;n es AV. 1 de Mayo - CL 44A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=936">
            <span class="ignoreAaa">26. </span>
            Br. Tocarema                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 44A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="27 de 105 El servicio para en: Urb. Pastrana y su direcci&oacute;n es AV. 1 de Mayo - CL 42F Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=938">
            <span class="ignoreAaa">27. </span>
            Urb. Pastrana                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 42F Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="28 de 105 El servicio para en: Br. Timiza y su direcci&oacute;n es AV. 1 de Mayo - CL 41G Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=940">
            <span class="ignoreAaa">28. </span>
            Br. Timiza                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41G Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="29 de 105 El servicio para en: Br. Timiza y su direcci&oacute;n es AV. 1 de Mayo - CL 41 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=942">
            <span class="ignoreAaa">29. </span>
            Br. Timiza                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="30 de 105 El servicio para en: Hsp. Occidente de Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 40B Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=944">
            <span class="ignoreAaa">30. </span>
            Hsp. Occidente de Kennedy                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 40B Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="31 de 105 El servicio para en: Br. Timiza y su direcci&oacute;n es AV. 1 de Mayo - CL 39C Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=946">
            <span class="ignoreAaa">31. </span>
            Br. Timiza                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 39C Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="32 de 105 El servicio para en: Br. Kennedy Supermanzana 6B y su direcci&oacute;n es Av. 1 de Mayo - CL 37 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7751">
            <span class="ignoreAaa">32. </span>
            Br. Kennedy Supermanzana 6B                                    </a>
          </div>
          <div class="estDireccion">
            Av. 1 de Mayo - CL 37 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="33 de 105 El servicio para en: Br. Provivienda Occidental y su direcci&oacute;n es AV. 1 de Mayo - CL 35A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=949">
            <span class="ignoreAaa">33. </span>
            Br. Provivienda Occidental                                    </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 35A Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="34 de 105 El servicio para en: Br. Hipotecho Occidental y su direcci&oacute;n es AV. Boyacá - CL 4 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1218">
            <span class="ignoreAaa">34. </span>
            Br. Hipotecho Occidental                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 4 Sur                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="35 de 105 El servicio para en: Pq. Mundo Aventura y su direcci&oacute;n es AV. Boyacá - CL 2A Bis"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1221">
            <span class="ignoreAaa">35. </span>
            Pq. Mundo Aventura                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 2A Bis                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="36 de 105 El servicio para en: Br. Triunfo de las Américas y su direcci&oacute;n es AV. Boyacá - CL 5A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1224">
            <span class="ignoreAaa">36. </span>
            Br. Triunfo de las Américas                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 5A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="37 de 105 El servicio para en: Avenida Américas y su direcci&oacute;n es AV. Boyacá - CL 7A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1227">
            <span class="ignoreAaa">37. </span>
            Avenida Américas                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 7A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="38 de 105 El servicio para en: Cooperativa de Sub-Oficiales y su direcci&oacute;n es AV. Boyacá - AC 8"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1230">
            <span class="ignoreAaa">38. </span>
            Cooperativa de Sub-Oficiales                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - AC 8                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="39 de 105 El servicio para en: Cooperativa de Sub-Oficiales y su direcci&oacute;n es AV. Boyacá - CL 9"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1233">
            <span class="ignoreAaa">39. </span>
            Cooperativa de Sub-Oficiales                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 9                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="40 de 105 El servicio para en: Avenida Alsacia y su direcci&oacute;n es AV. Boyacá - CL 11A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1236">
            <span class="ignoreAaa">40. </span>
            Avenida Alsacia                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 11A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="41 de 105 El servicio para en: Br. Villa Alsacia y su direcci&oacute;n es AV. Boyacá - CL 12A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1239">
            <span class="ignoreAaa">41. </span>
            Br. Villa Alsacia                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 12A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="42 de 105 El servicio para en: Av. Centenario y su direcci&oacute;n es AV. Boyacá - AV. Centenario"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1242">
            <span class="ignoreAaa">42. </span>
            Av. Centenario                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - AV. Centenario                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="43 de 105 El servicio para en: Br. Franco y su direcci&oacute;n es AV. Boyacá - AC 19"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1245">
            <span class="ignoreAaa">43. </span>
            Br. Franco                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - AC 19                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="44 de 105 El servicio para en: C.C. Montevideo Plaza y su direcci&oacute;n es AV. Boyacá - CL 21"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1247">
            <span class="ignoreAaa">44. </span>
            C.C. Montevideo Plaza                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 21                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="45 de 105 El servicio para en: Br. Esperanza Sur y su direcci&oacute;n es AV. Boyacá - CL 23"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1249">
            <span class="ignoreAaa">45. </span>
            Br. Esperanza Sur                                    </a>
          </div>
          <div class="estDireccion">
            AV. Boyacá - CL 23                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="46 de 105 El servicio para en: Urb. Carlos Lleras Restrepo y su direcci&oacute;n es Av. Esperanza - KR 71"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3061">
            <span class="ignoreAaa">46. </span>
            Urb. Carlos Lleras Restrepo                                    </a>
          </div>
          <div class="estDireccion">
            Av. Esperanza - KR 71                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="47 de 105 El servicio para en: Terminal de Transportes y su direcci&oacute;n es AV. Esperanza - KR 69D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1756">
            <span class="ignoreAaa">47. </span>
            Terminal de Transportes                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="48 de 105 El servicio para en: Col. Agustiniano Salitre y su direcci&oacute;n es AV. Esperanza - KR 69B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1757">
            <span class="ignoreAaa">48. </span>
            Col. Agustiniano Salitre                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="49 de 105 El servicio para en: C.C. Salitre Plaza y su direcci&oacute;n es AV. Esperanza - KR 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1758">
            <span class="ignoreAaa">49. </span>
            C.C. Salitre Plaza                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="50 de 105 El servicio para en: C.C. Salitre Plaza y su direcci&oacute;n es AV. Esperanza - KR 68A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1760">
            <span class="ignoreAaa">50. </span>
            C.C. Salitre Plaza                                    </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="51 de 105 El servicio para en: Imprenta Nacional de Colombia y su direcci&oacute;n es AK 68 - AV. La Esperanza"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=649">
            <span class="ignoreAaa">51. </span>
            Imprenta Nacional de Colombia                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AV. La Esperanza                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="52 de 105 El servicio para en: Banco de la Republica Central de Efectivo y su direcci&oacute;n es AK 68 - AC 26"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=651">
            <span class="ignoreAaa">52. </span>
            Banco de la Republica Central de Efectivo                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 26                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="53 de 105 El servicio para en: Br. Salitre Greco y su direcci&oacute;n es AK 68 - CL 46"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=655">
            <span class="ignoreAaa">53. </span>
            Br. Salitre Greco                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 46                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="54 de 105 El servicio para en: Pq. Metropolitano Simón Bolívar y su direcci&oacute;n es AK 68 - CL 51"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=659">
            <span class="ignoreAaa">54. </span>
            Pq. Metropolitano Simón Bolívar                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 51                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="55 de 105 El servicio para en: Pq. Metropolitano Simón Bolívar y su direcci&oacute;n es AK 68 - AC 63"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=663">
            <span class="ignoreAaa">55. </span>
            Pq. Metropolitano Simón Bolívar                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 63                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="56 de 105 El servicio para en: Pq. El Salitre y su direcci&oacute;n es AK 68 - AC 63"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=667">
            <span class="ignoreAaa">56. </span>
            Pq. El Salitre                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 63                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="57 de 105 El servicio para en: Pq. Aquapark y su direcci&oacute;n es AK 68 - AC 66"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=671">
            <span class="ignoreAaa">57. </span>
            Pq. Aquapark                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 66                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="58 de 105 El servicio para en: Br. J.J. Vargas y su direcci&oacute;n es AK 68 - CL 67G"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=675">
            <span class="ignoreAaa">58. </span>
            Br. J.J. Vargas                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 67G                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="59 de 105 El servicio para en: Pq. Metrópolis y su direcci&oacute;n es AK 68 - CL 74A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=678">
            <span class="ignoreAaa">59. </span>
            Pq. Metrópolis                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 74A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="60 de 105 El servicio para en: C.C. Metrópolis y su direcci&oacute;n es AK 68 - CL 75A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=681">
            <span class="ignoreAaa">60. </span>
            C.C. Metrópolis                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 75A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="61 de 105 El servicio para en: Avenida Calle 80 y su direcci&oacute;n es AK 68 - CL 79D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=684">
            <span class="ignoreAaa">61. </span>
            Avenida Calle 80                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 79D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="62 de 105 El servicio para en: Br. Entreríos y su direcci&oacute;n es AK 68 - CL 90"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=687">
            <span class="ignoreAaa">62. </span>
            Br. Entreríos                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 90                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="63 de 105 El servicio para en: Cafam Floresta y su direcci&oacute;n es AK 68 - CL 98"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=690">
            <span class="ignoreAaa">63. </span>
            Cafam Floresta                                    </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 98                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="64 de 105 El servicio para en: Br. Los Andes y su direcci&oacute;n es AC 100 - KR 66"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=28">
            <span class="ignoreAaa">64. </span>
            Br. Los Andes                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 66                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="65 de 105 El servicio para en: Br. Los Andes y su direcci&oacute;n es AC 100 - KR 64"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=31">
            <span class="ignoreAaa">65. </span>
            Br. Los Andes                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 64                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="66 de 105 El servicio para en: Estación Suba - Calle 100 y su direcci&oacute;n es AC 100 - KR 60 D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=34">
            <span class="ignoreAaa">66. </span>
            Estación Suba - Calle 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 60 D                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="67 de 105 El servicio para en: C.C. Iserra 100 y su direcci&oacute;n es AC 100 - KR 54"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=37">
            <span class="ignoreAaa">67. </span>
            C.C. Iserra 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 54                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="68 de 105 El servicio para en: Br. La Castellana y su direcci&oacute;n es AC 100 - KR 49"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=40">
            <span class="ignoreAaa">68. </span>
            Br. La Castellana                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 49                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="69 de 105 El servicio para en: Centro Empresarial Calle 100 y su direcci&oacute;n es AC 100 - TV 21"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=43">
            <span class="ignoreAaa">69. </span>
            Centro Empresarial Calle 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - TV 21                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="70 de 105 El servicio para en: Br. Chicó Norte III Sector y su direcci&oacute;n es AC 100 - KR 17"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=46">
            <span class="ignoreAaa">70. </span>
            Br. Chicó Norte III Sector                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 17                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="71 de 105 El servicio para en: Colsanitas CL 100 y su direcci&oacute;n es AC 100 - KR 11B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=49">
            <span class="ignoreAaa">71. </span>
            Colsanitas CL 100                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 11B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="72 de 105 El servicio para en: Universidad Militar Nueva Granada y su direcci&oacute;n es AC 100 - KR 10"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=51">
            <span class="ignoreAaa">72. </span>
            Universidad Militar Nueva Granada                                    </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 10                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="73 de 105 El servicio para en: Escuela de Caballería y su direcci&oacute;n es AK 7 - AC 100"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=764">
            <span class="ignoreAaa">73. </span>
            Escuela de Caballería                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 100                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="74 de 105 El servicio para en: Cantón Norte y su direcci&oacute;n es AK 7 - CL 104"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=766">
            <span class="ignoreAaa">74. </span>
            Cantón Norte                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 104                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="75 de 105 El servicio para en: Escuela de Caballería y su direcci&oacute;n es AK 7 - CL 108A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=770">
            <span class="ignoreAaa">75. </span>
            Escuela de Caballería                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 108A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="76 de 105 El servicio para en: Br. Santa Ana y su direcci&oacute;n es AK 7 - CL 110A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=774">
            <span class="ignoreAaa">76. </span>
            Br. Santa Ana                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 110A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="77 de 105 El servicio para en: C.C. Hacienda Santa Bárbara y su direcci&oacute;n es AK 7 - CL 114"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=778">
            <span class="ignoreAaa">77. </span>
            C.C. Hacienda Santa Bárbara                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 114                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="78 de 105 El servicio para en: Fundación Sagrado Corazón y su direcci&oacute;n es AK 7 - AC 116"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=782">
            <span class="ignoreAaa">78. </span>
            Fundación Sagrado Corazón                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 116                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="79 de 105 El servicio para en: Alcaldía de Usaquén y su direcci&oacute;n es AK 7 - CL 119"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=786">
            <span class="ignoreAaa">79. </span>
            Alcaldía de Usaquén                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 119                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="80 de 105 El servicio para en: C.C. Paseo Real y su direcci&oacute;n es AK 7 - CL 121"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=790">
            <span class="ignoreAaa">80. </span>
            C.C. Paseo Real                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 121                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="81 de 105 El servicio para en: Br. San Gabriel Norte II y su direcci&oacute;n es AK 7 - CL 126"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=794">
            <span class="ignoreAaa">81. </span>
            Br. San Gabriel Norte II                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 126                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="82 de 105 El servicio para en: Br. San Gabriel Norte y su direcci&oacute;n es AK 7 - AC 127"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=797">
            <span class="ignoreAaa">82. </span>
            Br. San Gabriel Norte                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 127                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="83 de 105 El servicio para en: Br. Ginebra II y su direcci&oacute;n es AK 7 - CL 127C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=800">
            <span class="ignoreAaa">83. </span>
            Br. Ginebra II                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 127C                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="84 de 105 El servicio para en: Br. Ginebra y su direcci&oacute;n es AK 7 - CL 130"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=803">
            <span class="ignoreAaa">84. </span>
            Br. Ginebra                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 130                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="85 de 105 El servicio para en: Br. Bosques de Medina y su direcci&oacute;n es AK 7 - CL 132"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=806">
            <span class="ignoreAaa">85. </span>
            Br. Bosques de Medina                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 132                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="86 de 105 El servicio para en: Br. Segundo Contador y su direcci&oacute;n es AK 7 - CL 135"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=809">
            <span class="ignoreAaa">86. </span>
            Br. Segundo Contador                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 135                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="87 de 105 El servicio para en: C.C. Palatino y su direcci&oacute;n es AK 7 - CL 140"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=812">
            <span class="ignoreAaa">87. </span>
            C.C. Palatino                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 140                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="88 de 105 El servicio para en: Br. Bosque de Pinos I y su direcci&oacute;n es AK 7 - CL 145"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=816">
            <span class="ignoreAaa">88. </span>
            Br. Bosque de Pinos I                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 145                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="89 de 105 El servicio para en: Colegio Pureza de María y su direcci&oacute;n es AK 7 - CL 147"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=818">
            <span class="ignoreAaa">89. </span>
            Colegio Pureza de María                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 147                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="90 de 105 El servicio para en: Colegio Grecolatino (Br. Bosque de Pinos III) y su direcci&oacute;n es AK 7 - CL 148"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=821">
            <span class="ignoreAaa">90. </span>
            Colegio Grecolatino (Br. Bosque de Pinos III)                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 148                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit"
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="91 de 105 El servicio para en: Br. Cedro Salazar y su direcci&oacute;n es AK 7 - CL 152"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=824">
            <span class="ignoreAaa">91. </span>
            Br. Cedro Salazar                                    </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 152                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="92 de 105 El servicio para en: Br. Barrancas Perlas del Norte y su direcci&oacute;n es AC 153 - kr 7B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=5329">
            <span class="ignoreAaa">92. </span>
            Br. Barrancas Perlas del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AC 153 - kr 7B                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="93 de 105 El servicio para en: Br. Barrancas Perlas del Norte y su direcci&oacute;n es AC 153 - 7F"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=5324">
            <span class="ignoreAaa">93. </span>
            Br. Barrancas Perlas del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AC 153 - 7F                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="94 de 105 El servicio para en: Br. Barrancas Kr 9 y su direcci&oacute;n es CL 155 - KR 9"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3242">
            <span class="ignoreAaa">94. </span>
            Br. Barrancas Kr 9                                    </a>
          </div>
          <div class="estDireccion">
            CL 155 - KR 9                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="95 de 105 El servicio para en: Br. La Liberia y su direcci&oacute;n es CL 153- KR12 C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8364">
            <span class="ignoreAaa">95. </span>
            Br. La Liberia                                    </a>
          </div>
          <div class="estDireccion">
            CL 153- KR12 C                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="96 de 105 El servicio para en: Br. La Liberia y su direcci&oacute;n es CL 153- KR14"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8365">
            <span class="ignoreAaa">96. </span>
            Br. La Liberia                                    </a>
          </div>
          <div class="estDireccion">
            CL 153- KR14                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="97 de 105 El servicio para en: Br. Villa Magdala y su direcci&oacute;n es AC 153 - KR 20"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3319">
            <span class="ignoreAaa">97. </span>
            Br. Villa Magdala                                    </a>
          </div>
          <div class="estDireccion">
            AC 153 - KR 20                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="98 de 105 El servicio para en: Estación Cardio Infantil y su direcci&oacute;n es Auto Norte - AC 161"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4462">
            <span class="ignoreAaa">98. </span>
            Estación Cardio Infantil                                    </a>
          </div>
          <div class="estDireccion">
            Auto Norte - AC 161                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="99 de 105 El servicio para en: Estación Toberín y su direcci&oacute;n es Auto Norte - CL 164"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7945">
            <span class="ignoreAaa">99. </span>
            Estación Toberín                                    </a>
          </div>
          <div class="estDireccion">
            Auto Norte - CL 164                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="100 de 105 El servicio para en: Calle 164 y su direcci&oacute;n es KR 21 - CL 164"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2279">
            <span class="ignoreAaa">100. </span>
            Calle 164                                    </a>
          </div>
          <div class="estDireccion">
            KR 21 - CL 164                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="101 de 105 El servicio para en: Br. Las Orquídeas y su direcci&oacute;n es KR 21 - CL 161A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2354">
            <span class="ignoreAaa">101. </span>
            Br. Las Orquídeas                                    </a>
          </div>
          <div class="estDireccion">
            KR 21 - CL 161A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="102 de 105 El servicio para en: Br. Estrella del Norte y su direcci&oacute;n es AC 161 - KR 19A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2185">
            <span class="ignoreAaa">102. </span>
            Br. Estrella del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AC 161 - KR 19A                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="103 de 105 El servicio para en: Br. Estrella del Norte y su direcci&oacute;n es AK 19 - CL 160"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2184">
            <span class="ignoreAaa">103. </span>
            Br. Estrella del Norte                                    </a>
          </div>
          <div class="estDireccion">
            AK 19 - CL 160                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="104 de 105 El servicio para en: Pquía. Santa María Magdalena y su direcci&oacute;n es AK 19 - CL 154"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2182">
            <span class="ignoreAaa">104. </span>
            Pquía. Santa María Magdalena                                    </a>
          </div>
          <div class="estDireccion">
            AK 19 - CL 154                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img class="iconParaderoEdit" src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="estNombre">
            <a class="changue-content"
              title="105 de 105 El servicio para en: Pq. Público Las Margaritas y su direcci&oacute;n es AK 19 - CL 152"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1952">
            <span class="ignoreAaa">105. </span>
            Pq. Público Las Margaritas                                    </a>
          </div>
          <div class="estDireccion">
            AK 19 - CL 152                                
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
    </div>
    <div class="recorrido2">
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="1 de 95 El servicio para en: Estación Mazurén y su direcci&oacute;n es Auto Norte - CL 152"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=6792">
            <span class="ignoreAaa">1. </span>
            Estación Mazurén                                        </a>
          </div>
          <div class="estDireccion">
            Auto Norte - CL 152                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="2 de 95 El servicio para en: Br. Las Margaritas II Sector y su direcci&oacute;n es AC 153 - AK 19"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3313">
            <span class="ignoreAaa">2. </span>
            Br. Las Margaritas II Sector                                        </a>
          </div>
          <div class="estDireccion">
            AC 153 - AK 19                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="3 de 95 El servicio para en: Br.Parques de Lorena y su direcci&oacute;n es CL 153- KR12 C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8366">
            <span class="ignoreAaa">3. </span>
            Br.Parques de Lorena                                        </a>
          </div>
          <div class="estDireccion">
            CL 153- KR12 C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="4 de 95 El servicio para en: Br.Parques de Lorena y su direcci&oacute;n es CL 153- KR14 Bis"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8367">
            <span class="ignoreAaa">4. </span>
            Br.Parques de Lorena                                        </a>
          </div>
          <div class="estDireccion">
            CL 153- KR14 Bis                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="5 de 95 El servicio para en: Museo Francisco de Paula Santander y su direcci&oacute;n es AK 7 - CL 150"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=734">
            <span class="ignoreAaa">5. </span>
            Museo Francisco de Paula Santander                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 150                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="6 de 95 El servicio para en: C.C. Show Place y su direcci&oacute;n es AK 7 - CL 147"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=737">
            <span class="ignoreAaa">6. </span>
            C.C. Show Place                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 147                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="7 de 95 El servicio para en: Br. Cedro Narváez y su direcci&oacute;n es AK 7 - CL 144"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=740">
            <span class="ignoreAaa">7. </span>
            Br. Cedro Narváez                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 144                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="8 de 95 El servicio para en: C.C. Palatino y su direcci&oacute;n es AK 7 - CL 140"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=743">
            <span class="ignoreAaa">8. </span>
            C.C. Palatino                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 140                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="9 de 95 El servicio para en: Br. Segundo Contador y su direcci&oacute;n es AK 7 - CL 135"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=746">
            <span class="ignoreAaa">9. </span>
            Br. Segundo Contador                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 135                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="10 de 95 El servicio para en: Br. Ginebra y su direcci&oacute;n es AK 7 - AC 134"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=748">
            <span class="ignoreAaa">10. </span>
            Br. Ginebra                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - AC 134                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="11 de 95 El servicio para en: Br. Bella Suiza y su direcci&oacute;n es AK 7 - CL 130"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=751">
            <span class="ignoreAaa">11. </span>
            Br. Bella Suiza                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 130                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="12 de 95 El servicio para en: Pq. Ginebra y su direcci&oacute;n es AK 7 - CL 127C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=754">
            <span class="ignoreAaa">12. </span>
            Pq. Ginebra                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 127C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="13 de 95 El servicio para en: Br. Bella Suiza y su direcci&oacute;n es AK 7 - CL 127A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=757">
            <span class="ignoreAaa">13. </span>
            Br. Bella Suiza                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 127A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="14 de 95 El servicio para en: Br. Santa Bárbara Oriental y su direcci&oacute;n es AK 7 - CL 124"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=760">
            <span class="ignoreAaa">14. </span>
            Br. Santa Bárbara Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 124                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="15 de 95 El servicio para en: Br. Santa Bárbara Oriental y su direcci&oacute;n es AK 7 - CL 123"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=763">
            <span class="ignoreAaa">15. </span>
            Br. Santa Bárbara Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 123                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="16 de 95 El servicio para en: Instituto Carlos Ardila Lülle y su direcci&oacute;n es AK 7 - CL 120"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=767">
            <span class="ignoreAaa">16. </span>
            Instituto Carlos Ardila Lülle                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 120                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="17 de 95 El servicio para en: Fundación Santa Fe de Bogotá y su direcci&oacute;n es AK 7 - CL 117"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=771">
            <span class="ignoreAaa">17. </span>
            Fundación Santa Fe de Bogotá                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 117                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="18 de 95 El servicio para en: C.C. Hacienda Santa Bárbara y su direcci&oacute;n es AK 7 - CL 114"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=775">
            <span class="ignoreAaa">18. </span>
            C.C. Hacienda Santa Bárbara                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 114                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="19 de 95 El servicio para en: Br. Santa Ana Occidental y su direcci&oacute;n es AK 7 - CL 110"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=779">
            <span class="ignoreAaa">19. </span>
            Br. Santa Ana Occidental                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 110                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="20 de 95 El servicio para en: Canal Molinos y su direcci&oacute;n es AK 7 - CL 107A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=783">
            <span class="ignoreAaa">20. </span>
            Canal Molinos                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 107A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="21 de 95 El servicio para en: Escuela de Caballería y su direcci&oacute;n es AK 7 - CL 106"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=787">
            <span class="ignoreAaa">21. </span>
            Escuela de Caballería                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 106                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="22 de 95 El servicio para en: Br. El Pedregal y su direcci&oacute;n es AK 7 - CL 102"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=791">
            <span class="ignoreAaa">22. </span>
            Br. El Pedregal                                        </a>
          </div>
          <div class="estDireccion">
            AK 7 - CL 102                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="23 de 95 El servicio para en: Escuela de Infantería y su direcci&oacute;n es AC 100 - KR 8"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=2">
            <span class="ignoreAaa">23. </span>
            Escuela de Infantería                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 8                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="24 de 95 El servicio para en: Urb. Conjunto de La 100 y su direcci&oacute;n es AC 100 - KR 8A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=4">
            <span class="ignoreAaa">24. </span>
            Urb. Conjunto de La 100                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 8A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="25 de 95 El servicio para en: Escuela de Infantería y su direcci&oacute;n es AC 100 - KR 11A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=6">
            <span class="ignoreAaa">25. </span>
            Escuela de Infantería                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 11A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="26 de 95 El servicio para en: Br. Rincón del Chicó y su direcci&oacute;n es AC 100 - KR 11B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8">
            <span class="ignoreAaa">26. </span>
            Br. Rincón del Chicó                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 11B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="27 de 95 El servicio para en: Br. Chicó Navarra y su direcci&oacute;n es AC 100 - KR 16"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=9">
            <span class="ignoreAaa">27. </span>
            Br. Chicó Navarra                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 16                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="28 de 95 El servicio para en: Br. Santa Bibiana y su direcci&oacute;n es AC 100 - KR 19A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=10">
            <span class="ignoreAaa">28. </span>
            Br. Santa Bibiana                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 19A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="29 de 95 El servicio para en: Autopista Norte y su direcci&oacute;n es AC 100 - KR 21"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=11">
            <span class="ignoreAaa">29. </span>
            Autopista Norte                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 21                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="30 de 95 El servicio para en: Br. Estoril y su direcci&oacute;n es AC 100 - KR 47A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=14">
            <span class="ignoreAaa">30. </span>
            Br. Estoril                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 47A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="31 de 95 El servicio para en: C.C. Iserra 100 y su direcci&oacute;n es AC 100 - TV 55"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=17">
            <span class="ignoreAaa">31. </span>
            C.C. Iserra 100                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - TV 55                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="32 de 95 El servicio para en: Pq. Andes Norte y su direcci&oacute;n es AC 100 - KR 61"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=20">
            <span class="ignoreAaa">32. </span>
            Pq. Andes Norte                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 61                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="33 de 95 El servicio para en: Br. Julio Flórez y su direcci&oacute;n es AC 100 - KR 65"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=23">
            <span class="ignoreAaa">33. </span>
            Br. Julio Flórez                                        </a>
          </div>
          <div class="estDireccion">
            AC 100 - KR 65                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="34 de 95 El servicio para en: Br. Los Andes y su direcci&oacute;n es AK 68 - CL 99"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=26">
            <span class="ignoreAaa">34. </span>
            Br. Los Andes                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 99                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="35 de 95 El servicio para en: Cafam Floresta y su direcci&oacute;n es AK 68 - CL 95"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=468">
            <span class="ignoreAaa">35. </span>
            Cafam Floresta                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 95                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="36 de 95 El servicio para en: Avenida Calle 80 y su direcci&oacute;n es AK 68 - AC 80"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=471">
            <span class="ignoreAaa">36. </span>
            Avenida Calle 80                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 80                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="37 de 95 El servicio para en: Éxito Calle 80 y su direcci&oacute;n es AK 68 - AC 80"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=474">
            <span class="ignoreAaa">37. </span>
            Éxito Calle 80                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 80                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="38 de 95 El servicio para en: C.C. Metrópolis y su direcci&oacute;n es AK 68 - CL 76A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=477">
            <span class="ignoreAaa">38. </span>
            C.C. Metrópolis                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 76A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="39 de 95 El servicio para en: Pq. Metrópolis y su direcci&oacute;n es AK 68 - AC 72"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=480">
            <span class="ignoreAaa">39. </span>
            Pq. Metrópolis                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 72                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="40 de 95 El servicio para en: Br. Bellavista Occidental y su direcci&oacute;n es AK 68 - CL 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=483">
            <span class="ignoreAaa">40. </span>
            Br. Bellavista Occidental                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 68B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="41 de 95 El servicio para en: Cruz Roja y su direcci&oacute;n es AK 68 - CL 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=487">
            <span class="ignoreAaa">41. </span>
            Cruz Roja                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 68B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="42 de 95 El servicio para en: Colegio Cafam y su direcci&oacute;n es AK 68 - CL 64C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=491">
            <span class="ignoreAaa">42. </span>
            Colegio Cafam                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 64C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="43 de 95 El servicio para en: Coliseo El Salitre y su direcci&oacute;n es AK 68 - CL 57"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=495">
            <span class="ignoreAaa">43. </span>
            Coliseo El Salitre                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 57                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="44 de 95 El servicio para en: Pq. Metropolitano Simón Bolívar y su direcci&oacute;n es AK 68 - CL 57"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=499">
            <span class="ignoreAaa">44. </span>
            Pq. Metropolitano Simón Bolívar                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 57                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleC.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="45 de 95 El servicio para en: Compensar y su direcci&oacute;n es AK 68 - CL 49A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=504">
            <span class="ignoreAaa">45. </span>
            Compensar                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 49A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="46 de 95 El servicio para en: AC 26 y su direcci&oacute;n es AK 68 - CL 44"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=506">
            <span class="ignoreAaa">46. </span>
            AC 26                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - CL 44                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="47 de 95 El servicio para en: Bco. de la República Central de Efectivo y su direcci&oacute;n es AK 68 - AC 26"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=510">
            <span class="ignoreAaa">47. </span>
            Bco. de la República Central de Efectivo                                        </a>
          </div>
          <div class="estDireccion">
            AK 68 - AC 26                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="48 de 95 El servicio para en: Imprenta Nacional de Colombia y su direcci&oacute;n es AV. Esperanza - KR 68A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1761">
            <span class="ignoreAaa">48. </span>
            Imprenta Nacional de Colombia                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="49 de 95 El servicio para en: C.C. Salitre Plaza y su direcci&oacute;n es AV. Esperanza - KR 68B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1752">
            <span class="ignoreAaa">49. </span>
            C.C. Salitre Plaza                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 68B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="50 de 95 El servicio para en: Maloka y su direcci&oacute;n es AV. Esperanza - KR 69"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1748">
            <span class="ignoreAaa">50. </span>
            Maloka                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="51 de 95 El servicio para en: Br. La Esperanza Norte y su direcci&oacute;n es AV. Esperanza - KR 69D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1735">
            <span class="ignoreAaa">51. </span>
            Br. La Esperanza Norte                                        </a>
          </div>
          <div class="estDireccion">
            AV. Esperanza - KR 69D                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="52 de 95 El servicio para en: Avenida Esperanza y su direcci&oacute;n es AV. Boyacá - AV. Esperanza"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1105">
            <span class="ignoreAaa">52. </span>
            Avenida Esperanza                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - AV. Esperanza                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="53 de 95 El servicio para en: C.C. Los Tres Elefantes y su direcci&oacute;n es AV. Boyacá - CL 23"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1108">
            <span class="ignoreAaa">53. </span>
            C.C. Los Tres Elefantes                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 23                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="54 de 95 El servicio para en: C.C Montevideo Plaza y su direcci&oacute;n es AV. Boyacá - CL 22"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1111">
            <span class="ignoreAaa">54. </span>
            C.C Montevideo Plaza                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 22                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="55 de 95 El servicio para en: Avenida Calle 17 y su direcci&oacute;n es AV. Boyacá - CL 17"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1114">
            <span class="ignoreAaa">55. </span>
            Avenida Calle 17                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 17                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="56 de 95 El servicio para en: Br. Interindustrial y su direcci&oacute;n es AV. Boyacá - AV. Centenario"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1117">
            <span class="ignoreAaa">56. </span>
            Br. Interindustrial                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - AV. Centenario                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="57 de 95 El servicio para en: Br. Nuevo Techo y su direcci&oacute;n es AV. Boyacá - CL 12 Bis"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1120">
            <span class="ignoreAaa">57. </span>
            Br. Nuevo Techo                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 12 Bis                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="58 de 95 El servicio para en: Avenida Alsacia y su direcci&oacute;n es AV. Boyacá - CL 11B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1123">
            <span class="ignoreAaa">58. </span>
            Avenida Alsacia                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 11B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="59 de 95 El servicio para en: Cooperativa de Sub-Oficiales y su direcci&oacute;n es AV. Boyacá - CL 10A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1126">
            <span class="ignoreAaa">59. </span>
            Cooperativa de Sub-Oficiales                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 10A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="60 de 95 El servicio para en: Bavaria y su direcci&oacute;n es AV. Boyacá - CL 8A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1129">
            <span class="ignoreAaa">60. </span>
            Bavaria                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 8A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="61 de 95 El servicio para en: Avenida Américas y su direcci&oacute;n es AV. Boyacá - CL 6D"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1132">
            <span class="ignoreAaa">61. </span>
            Avenida Américas                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 6D                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="62 de 95 El servicio para en: Br. Las Américas Occidental y su direcci&oacute;n es AV. Boyacá - CL 4"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1135">
            <span class="ignoreAaa">62. </span>
            Br. Las Américas Occidental                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 4                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="63 de 95 El servicio para en: Pq. Mundo Aventura y su direcci&oacute;n es AV. Boyacá - CL 2A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1138">
            <span class="ignoreAaa">63. </span>
            Pq. Mundo Aventura                                        </a>
          </div>
          <div class="estDireccion">
            AV. Boyac� - CL 2A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="64 de 95 El servicio para en: Br. Ciudad Kennedy Oriental y su direcci&oacute;n es AV. 1 de Mayo - CL 35 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=908">
            <span class="ignoreAaa">64. </span>
            Br. Ciudad Kennedy Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 35 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="65 de 95 El servicio para en: CAI Oneida y su direcci&oacute;n es AV. 1 de Mayo - CL 35B Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=910">
            <span class="ignoreAaa">65. </span>
            CAI Oneida                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 35B Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="66 de 95 El servicio para en: Br. Ciudad Kennedy Oriental y su direcci&oacute;n es AV. 1 de Mayo - CL 38 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=912">
            <span class="ignoreAaa">66. </span>
            Br. Ciudad Kennedy Oriental                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 38 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="67 de 95 El servicio para en: Hsp. Occidente de Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 40B Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=914">
            <span class="ignoreAaa">67. </span>
            Hsp. Occidente de Kennedy                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 40B Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="68 de 95 El servicio para en: Br. Ciudad Kennedy Central y su direcci&oacute;n es AV. 1 de Mayo - CL 41 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=916">
            <span class="ignoreAaa">68. </span>
            Br. Ciudad Kennedy Central                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="69 de 95 El servicio para en: Urb. Ciudad Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 41 G Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=918">
            <span class="ignoreAaa">69. </span>
            Urb. Ciudad Kennedy                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 41 G Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="70 de 95 El servicio para en: Br. Ciudad Kennedy y su direcci&oacute;n es AV. 1 de Mayo - CL 42C Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=920">
            <span class="ignoreAaa">70. </span>
            Br. Ciudad Kennedy                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 42C Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="71 de 95 El servicio para en: Colegio Giraldilla y su direcci&oacute;n es AV. 1 de Mayo - CL 45 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=922">
            <span class="ignoreAaa">71. </span>
            Colegio Giraldilla                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 45 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="72 de 95 El servicio para en: Br. Pastrana y su direcci&oacute;n es AV. 1 de Mayo - CL 50 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=924">
            <span class="ignoreAaa">72. </span>
            Br. Pastrana                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 50 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="73 de 95 El servicio para en: Br. Casablanca y su direcci&oacute;n es AV. 1 de Mayo - CL 50 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=926">
            <span class="ignoreAaa">73. </span>
            Br. Casablanca                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - CL 50 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleB.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="74 de 95 El servicio para en: Br. Casablanca y su direcci&oacute;n es AV. 1 de Mayo - AV. A. Mejía"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=928">
            <span class="ignoreAaa">74. </span>
            Br. Casablanca                                        </a>
          </div>
          <div class="estDireccion">
            AV. 1 de Mayo - AV. A. Mej�a                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="75 de 95 El servicio para en: Br. Class y su direcci&oacute;n es AV. A. Mejía  - CL 57 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1005">
            <span class="ignoreAaa">75. </span>
            Br. Class                                        </a>
          </div>
          <div class="estDireccion">
            AV. A. Mej�a  - CL 57 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img
            src="info/transmilenio/mod/Rutas/img/multipleA.jpg"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="76 de 95 El servicio para en: Br. Class y su direcci&oacute;n es AV. A. Mejía - CL 57D Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1007">
            <span class="ignoreAaa">76. </span>
            Br. Class                                        </a>
          </div>
          <div class="estDireccion">
            AV. A. Mej�a - CL 57D Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="77 de 95 El servicio para en: Urb. Clarelandia y su direcci&oacute;n es AV. Bosa - KR 80B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8274">
            <span class="ignoreAaa">77. </span>
            Urb. Clarelandia                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="78 de 95 El servicio para en: Colegio Claretiano y su direcci&oacute;n es AV. Bosa - KR 80J"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8275">
            <span class="ignoreAaa">78. </span>
            Colegio Claretiano                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 80J                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="79 de 95 El servicio para en: Br. Argelia II y su direcci&oacute;n es AV. Bosa - KR 81A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8276">
            <span class="ignoreAaa">79. </span>
            Br. Argelia II                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 81A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="80 de 95 El servicio para en: La Paz Bosa y su direcci&oacute;n es AV. Bosa - KR 82I"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8277">
            <span class="ignoreAaa">80. </span>
            La Paz Bosa                                        </a>
          </div>
          <div class="estDireccion">
            AV. Bosa - KR 82I                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="81 de 95 El servicio para en: Br. La Paz y su direcci&oacute;n es AV. C. de Cali - CL 61 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=3696">
            <span class="ignoreAaa">81. </span>
            Br. La Paz                                        </a>
          </div>
          <div class="estDireccion">
            AV. C. de Cali - CL 61 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="82 de 95 El servicio para en: Br. Villa Magda y su direcci&oacute;n es CL 62 Sur - KR 86G"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1653">
            <span class="ignoreAaa">82. </span>
            Br. Villa Magda                                        </a>
          </div>
          <div class="estDireccion">
            CL 62 Sur - KR 86G                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="83 de 95 El servicio para en: Desarrollo Bosa Nova II Sector y su direcci&oacute;n es KR 87C - CL 61A Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1654">
            <span class="ignoreAaa">83. </span>
            Desarrollo Bosa Nova II Sector                                        </a>
          </div>
          <div class="estDireccion">
            KR 87C - CL 61A Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="84 de 95 El servicio para en: Br. Villa Nora y su direcci&oacute;n es CL 59C Sur - KR 87F"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1655">
            <span class="ignoreAaa">84. </span>
            Br. Villa Nora                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87F                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="85 de 95 El servicio para en: Br. El Libertador II y su direcci&oacute;n es CL 59C Sur - KR 87I"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1656">
            <span class="ignoreAaa">85. </span>
            Br. El Libertador II                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 87I                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="86 de 95 El servicio para en: Br. La Libertad y su direcci&oacute;n es CL 59C Sur - KR 88H"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1657">
            <span class="ignoreAaa">86. </span>
            Br. La Libertad                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 88H                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="87 de 95 El servicio para en: Br. La Libertad y su direcci&oacute;n es CL 59C Sur - KR 89A"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1658">
            <span class="ignoreAaa">87. </span>
            Br. La Libertad                                        </a>
          </div>
          <div class="estDireccion">
            CL 59C Sur - KR 89A                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="88 de 95 El servicio para en: Br. Las Margaritas III y su direcci&oacute;n es CL 63 Sur - KR 91"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8049">
            <span class="ignoreAaa">88. </span>
            Br. Las Margaritas III                                        </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 91                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="89 de 95 El servicio para en: Br. Las Margaritas y su direcci&oacute;n es CL 63 Sur - KR 93C"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8050">
            <span class="ignoreAaa">89. </span>
            Br. Las Margaritas                                        </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 93C                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="90 de 95 El servicio para en: Br. Santiago de Atalayas y su direcci&oacute;n es CL 63 Sur - KR 97 B"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1662">
            <span class="ignoreAaa">90. </span>
            Br. Santiago de Atalayas                                        </a>
          </div>
          <div class="estDireccion">
            CL 63 Sur - KR 97 B                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="91 de 95 El servicio para en: Br. San Bernardino XVI y su direcci&oacute;n es KR 98B - CL 65 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1806">
            <span class="ignoreAaa">91. </span>
            Br. San Bernardino XVI                                        </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 65 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="92 de 95 El servicio para en: Br. San Bernardino y su direcci&oacute;n es KR 98B - CL 69 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1850">
            <span class="ignoreAaa">92. </span>
            Br. San Bernardino                                        </a>
          </div>
          <div class="estDireccion">
            KR 98B - CL 69 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="93 de 95 El servicio para en: Ciudadela El Recreo y su direcci&oacute;n es KR 97C - CL 71 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=1851">
            <span class="ignoreAaa">93. </span>
            Ciudadela El Recreo                                        </a>
          </div>
          <div class="estDireccion">
            KR 97C - CL 71 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="94 de 95 El servicio para en: San Bernardino y su direcci&oacute;n es KR 97C - CL 72 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=8368">
            <span class="ignoreAaa">94. </span>
            San Bernardino                                        </a>
          </div>
          <div class="estDireccion">
            KR 97C - CL 72 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
      <div class="estacionRecorrido">
        <div>
          <img src="info/transmilenio/mod/Rutas/img/iconConv.png"/>
        </div>
        <div class="infoParada">
          <div class="changue-content estNombre" class="estNombre">
            <a title="95 de 95 El servicio para en: Br. San Bernardino XIX y su direcci&oacute;n es KR 95A - CL 74 Sur"
              href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=paradas&amp;paradero=7796">
            <span class="ignoreAaa">95. </span>
            Br. San Bernardino XIX                                        </a>
          </div>
          <div class="estDireccion">
            KR 95A - CL 74 Sur                                    
          </div>
          <div class="vagonest">
          </div>
        </div>
      </div>
    </div>
    <script type="text/javascript">
      $(document).ready(function () {
          $(".recorrido2").each(function () {
              $(this).hide();
          });
          $(".checkSentido").click(function () {
              if ($(this).val() == "1") {
                  $(".recorrido1").each(function () {
                      $(this).show();
                  });
                  $(".recorrido2").each(function () {
                      $(this).hide();
                  });
                  $("#textoZonaOrigen").text("Usaqu\u00e9n");
                  $("#textoZonaDestino").text("Bosa");
              }
              if ($(this).val() == "2") {
                  $(".recorrido1").each(function () {
                      $(this).hide();
                  });
                  $(".recorrido2").each(function () {
                      $(this).show();
                  });
                  $("#textoZonaOrigen").text("Bosa");
                  $("#textoZonaDestino").text("Usaqu\u00e9n");
              }
          });
      });
    </script>
  </div>
  <div class="detalleServicio detalleServicioZonal">
    <div class="titleDetalleServicio">
      <h5
        class="titleDetalleServicio">Detalles del Servicio</h5>
    </div>
    <div class="horarioFuncionamiento">
      <span class="fa fa-clock"><span>Horario de Funcionamiento</span></span>
      <p title="Lunes a S&aacute;bado 04:00 AM - 11:00 PM" class="label label-horario">L-S            | 04:00 AM            - 11:00 PM</p>
      &nbsp;
      <p title="Domingo y Festivo 05:00 AM - 10:00 PM" class="label label-horario">D-F            | 05:00 AM            - 10:00 PM</p>
      &nbsp;                
    </div>
    <div class="infoOrigenDestino">
      <div class="estOrigen">
        <span class="fa fa-circle-blank"></span>
        <span title="Zona Origen Usaqu&eacute;n">
        <strong>Zona Origen: </strong>
        </span>
        <span id="textoZonaOrigen">Usaqu&eacute;n</span>
      </div>
      <div class="estDestino">
        <span class="fa fa-circle"></span>
        <span title="Zona Destino Bosa">
        <strong>Zona Destino: </strong>
        </span>
        <span id="textoZonaDestino">Bosa</span>
      </div>
    </div>
    <div class="ConttipoRuta">
      <span class="labeltipoRuta"
        title="Tipo de ruta Urbanas">Tipo de ruta                        </span>
      <span
        class="nombretipoRutaInfo">Urbanas</span>
    </div>
    <div class="fechas_pub_mod">
      <span class="fa fa-calendar"></span>
      <span class="compartirRedes">Fecha de publicaci&oacute;n:</span>
      <span>13/01/2018</span>
      <br>
      <span class="fa fa-calendar"></span>
      <span class="compartirRedes">&Uacuteltima actualizaci&oacute;n  :</span>
      <span>01/09/2021</span>
    </div>
    <div class="container_visitas">
      <span class="fa fa-group"></span><span class="compartirRedes">N&uacute;mero de visitas: </span><span>76941</span>                
    </div>
    <div class="compartirRedes compartirRedesZonal">
      <span>Compartir ruta:</span>
      <a title="Compartir ruta Toberín - Metrovivienda en facebook"
        href="http://www.facebook.com/share.php?u=https%253A%252F%252Fwww.transmilenio.gov.co%253A443%252Floader.php%253FlServicio%253DRutas%2526lTipo%253Dbusqueda%2526lFuncion%253DrutaZonal%2526idRuta%253D229%2526tipoRuta%253D8"
        onClick="window.open(this.href, this.target, 'width=550,height=420');
        return false;"
        target="popup">
      <span
        title="Compartir ruta Toberín - Metrovivienda en facebook"
        class="fa fa-facebook fa-2x"></span>
      </a>
      <a title="Compartir ruta Toberín - Metrovivienda  en twitter"
        href="http://twitter.com/intent/tweet?text=Z8+Tober%C3%ADn+-+Metr...+https%253A%252F%252Fwww.transmilenio.gov.co%253A443%252Floader.php%253FlServicio%253DRutas%2526lTipo%253Dbusqueda%2526lFuncion%253DrutaZonal%2526idRuta%253D229%2526tipoRuta%253D8"
        target="popup"
        onclick="window.open(this.href, this.target, 'width=550,height=420');
        return false;"
        title="Compartir en Twitter">
      <span
        title="Compartir ruta Toberín - Metrovivienda  en twitter"
        class="fa fa-twitter fa-2x"></span>
      </a>
      <!--aqui estoy-->
      <a href='https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=enviaramgRutas&amp;idRuta=229&amp;tipoRuta=8'
        title="Enviar por correo electronico Toberín - Metrovivienda"
        onclick="window.open(this.href, 'Plantillas', 'width=580,height=300,resizable=yes,scrollbars=yes,locationbar=yes,left=100, top=50');
        return false;"
        class="">
      <span title="Enviar por correo electronico Toberín - Metrovivienda"
        class="fa fa-envelope fa-2x"></span>
      </a>
      <a href="whatsapp://send?text=https%253A%252F%252Fwww.transmilenio.gov.co%253A443%252Floader.php%253FlServicio%253DRutas%2526lTipo%253Dbusqueda%2526lFuncion%253DrutaZonal%2526idRuta%253D229%2526tipoRuta%253D8"
        data-action="share/whatsapp/share" target="_blank" class="whatsaap-movil"><span
        class="fa fa-whatsapp fa-2x"></span></a>
    </div>
  </div>
</div>
<div class="contentCaracteristicasRutaTab" id="contentCaracteristicasRutaTab">
  <div class="contEsquemaRutaZonal">
    <p class="titleEuqema">Esquema de la ruta</p>
    <p class="infoEsquemaRuta">San Cristóbal Nte, Toberín, Las Margaritas, Las Orquídeas, Cedro Salazar, Las Acacias, Ginebra, Bella Suiza, Los Alpes, Santa Bárbara Oriental, Cantón Norte, Pasadena, La Castellana, Las Florestas, Los Andes, Metrópolis, Pq. Popular Salitre, Bosque Popular, Pq. Simón Bolívar, El Salitre, Capellanía, Terminal de Transporte, Villa Alsacia, Interindustrial, Bavaria, Ciudad Kennedy, Casablaca, Timiza, Roma, Bosa, Jiménez de Quesada, Bosa Nova, Las Margaritas, Chicó Sur y San Bernardino.</p>
  </div>
  <div class="contLstAvenidas">
    <p class="parrafoAvenidas">
      <span class="fa fa-map-marker" title="Avenidas Principales"></span>
      Avenidas Principales:
      Avenida 1&deg; de Mayo, Avenida Boyac&aacute;, Avenida Carrera 68, Avenida Calle 100, Carrera 7                
    </p>
  </div>
  <div class="contOperadores">
    <p class="parrafoOperadores">
      <span class="icon-operadores" title="Operadores de la Ruta"></span>
      Operadores de la Ruta:
      CONSORCIO EXPRESS S.A.S. y EMPRESA DE TRANSPORTE INTEGRADO DE BOGOT&Aacute; - ETIB S.A.S.                
    </p>
  </div>
  <div class="contEsquemaRutaZonal">
    <p class="titleEsquema">Tabla de Ruta</p>
    <div class="infoTablaRuta">
      <p><strong>Cuando el bus va hacia Tober&iacute;n</strong></p>
      <div class="tablaruta">
        <table align="left" border="0.5" cellpadding="1" cellspacing="1" style="width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #e5ebbd;"><strong>Tober&iacute;n</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 63S</td>
              <td class="tablaRutaParada">Bosa</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. 1&deg;/Mayo</td>
              <td class="tablaRutaParada">Hsp. Kennedy</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. Boyac&aacute;</td>
              <td class="tablaRutaParada">Ciudad Salitre</td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 68</td>
              <td class="tablaRutaParada">Metr&oacute;polis</td>
            </tr>
          </tbody>
        </table>
        <table align="left" border="0" cellpadding="1" cellspacing="1" style="margin-left:15px; width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #e5ebbd;"><strong>Tober&iacute;n</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AC 100</td>
              <td class="tablaRutaParada">C.C. Iserra</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AK 7</td>
              <td class="tablaRutaParada">Cant&oacute;n Norte</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 147</td>
              <td class="tablaRutaParada">Cedro Salazar</td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 19</td>
              <td class="tablaRutaParada">El Tober&iacute;n</td>
            </tr>
          </tbody>
        </table>
      </div>
      <p><strong>Cuando el bus va hacia Metrovivienda</strong></p>
      <div class="tablaruta">
        <table align="left" border="0.5" cellpadding="1" cellspacing="1" style="width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #bdd9ea;"><strong>Metrovivienda</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 19</td>
              <td class="tablaRutaParada">Las Margaritas</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 147</td>
              <td class="tablaRutaParada">Los Caobos</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AK 7</td>
              <td class="tablaRutaParada">Cant&oacute;n Norte</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AC 100</td>
              <td class="tablaRutaParada">C.C, Iserra</td>
            </tr>
          </tbody>
        </table>
        <table align="left" border="0" cellpadding="1" cellspacing="1" style="margin-left:15px; width:300px">
          <tbody>
            <tr>
              <td class="tablaNomRuta" colspan="2"><strong>Z8</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaNombreRuta" colspan="2" style="background-color: #bdd9ea;"><strong>Metrovivienda</strong></td>
            </tr>
            <tr>
              <td class="tablaRutaGuiaN">AK 68</td>
              <td class="tablaRutaParada">Pq. Sim&oacute;n Bol&iacute;var</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. Boyac&aacute;</td>
              <td class="tablaRutaParada">Villa Alsacia</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">AV. 1&deg;/Mayo</td>
              <td class="tablaRutaParada">Casablanca</td>
            </tr>
            <tr>
              <td class="tablaRutaGuia">CL 63 S</td>
              <td class="tablaRutaParada">El Recreo</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
  <div class="contDescargas">
    <p class="titleDescargas"><img class="downPlegable"
      src="info/transmilenio/mod/Rutas/img/nubeDownload.png"/>  Descargas                </p>
    <div>
      <ul class="download-list">
        <!-- <a href="" target="_blank" class="linkMapaRuta" title=""></a> -->
        <li>
          <a href="info/transmilenio/media/MapaRuta229.jpg"
            class="linkMapaRuta"
            title="Mapa de la ruta Z8"
            target="_blank">Mapa de la ruta Z8</a>
        </li>
        <!-- <a href="" target="_blank" class="linkPuntoParada" title="" ></a>-->
        <li>
          <a href="info/transmilenio/media/ParadasRuta229.jpg"
            class="linkPuntoParada"
            title="Puntos de parada Z8"
            target="_blank"> Puntos de parada Z8</a>
        </li>
        <li>
          <a href="https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&amp;lTipo=busqueda&amp;lFuncion=descargaPlegable&amp;idRuta=229&amp;ext=pdf" class="linkPlegableRuta"
            title="Plegable de la ruta Z8"
            target="_blank">Plegable de la ruta Z8</a>
        </li>
      </ul>
    </div>
  </div>
  <div class="contEnlacesInteres">
    <p class="titleEnlacesInteres">Enlaces de Inter&eacute;s</p>
    <div class="infoEnlacesInteres">
      <a target="_blank" href="https://redrecarga.rbsas.co/personalizacion"
        title="Consulta los puntos de personalizaci&oacute;n de la tarjeta tu llave"
        class="linkLlavePer">Consulta los puntos de personalizaci&oacute;n de la tarjeta tu llave</a>
      <a target="_blank" href="https://www.tullaveplus.gov.co/web/guest/puntos-de-recarga"
        title="Consulta los puntos de recarga de la tarjeta tu llave"
        class="linkLlaveRec">Consulta los puntos de recarga de la tarjeta tu llave</a>
    </div>
  </div>
</div>