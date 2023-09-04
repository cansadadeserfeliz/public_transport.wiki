# Ubicación de los buses de la ruta

URL: `https://tmsa-transmiapp-shvpc.uc.r.appspot.com//location/ruta?ruta=K309`

```
:method: POST
:scheme: https
:headers
appid: XXX
user-agent: MetroBus/2.0.7 (com.nexura.transmilenio; build:303; iOS 16.6.0) Alamofire/2.0.7
```

Response: 

```json
[
    {
        "id": "104769",
        "route_id": 6970,
        "latitude": 4.736513125615766,
        "longitude": -74.04410713040255,
        "label": "Z10-4769",
        "lasttime": "09:49:34 PM",
        "ruta_extraida": "Z8",
        "posicion": 41225
    },
    {
        "id": "102241",
        "route_id": 6970,
        "latitude": 4.616990270441081,
        "longitude": -74.1539510247865,
        "label": "Z10-2241",
        "lasttime": "09:49:34 PM",
        "ruta_extraida": "Z8",
        "posicion": 68704
    },
    {
        "id": "104766",
        "route_id": 6970,
        "latitude": 4.722784062708854,
        "longitude": -74.02598598706264,
        "label": "Z10-4766",
        "lasttime": "09:49:38 PM",
        "ruta_extraida": "Z8",
        "posicion": 33606
    },
    {
        "id": "104727",
        "route_id": 6970,
        "latitude": 4.6096398015515065,
        "longitude": -74.18027383638623,
        "label": "Z10-4727",
        "lasttime": "09:49:04 PM",
        "ruta_extraida": "Z8",
        "posicion": 71904
    },
    {
        "id": "104191",
        "route_id": 6970,
        "latitude": 4.660394340022016,
        "longitude": -74.09786917224912,
        "label": "Z10-4191",
        "lasttime": "09:49:34 PM",
        "ruta_extraida": "Z8",
        "posicion": 19963
    },
    {
        "id": "104717",
        "route_id": 6970,
        "latitude": 4.684877235816763,
        "longitude": -74.04746828164296,
        "label": "Z10-4717",
        "lasttime": "09:49:04 PM",
        "ruta_extraida": "Z8",
        "posicion": 50413
    }
]
```

# Lista de troncales de Transmilenio

URL: `https://www.transmilenio.gov.co/loader.php?lServicio=Rutas&lTipo=api&lFuncion=allTroncales`

```
method	GET
:scheme	https
:path	/loader.php?lServicio=Rutas&lTipo=api&lFuncion=allTroncales
```

Response:

```json
{
    "lista_troncales": [
        {
            "id": "1",
            "nombre": "Caracas",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#00398B",
            "letra": "A",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal1.pdf"
        },
        {
            "id": "2",
            "nombre": "Autonorte",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#95B734",
            "letra": "B",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal2.pdf"
        },
        {
            "id": "3",
            "nombre": "Suba",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#EABF3B",
            "letra": "C",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal3.pdf"
        },
        {
            "id": "4",
            "nombre": "Calle 80",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#7B6CA7",
            "letra": "D",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal4.pdf"
        },
        {
            "id": "5",
            "nombre": "NQS Central",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#9C6C0C",
            "letra": "E",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal5.pdf"
        },
        {
            "id": "6",
            "nombre": "Am&eacute;ricas",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#BB0615",
            "letra": "F",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal6.pdf"
        },
        {
            "id": "7",
            "nombre": "NQS Sur",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#3D9CD7",
            "letra": "G",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal7.pdf"
        },
        {
            "id": "8",
            "nombre": "Caracas Sur",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#D88C00",
            "letra": "H",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal8.pdf"
        },
        {
            "id": "9",
            "nombre": "Eje Ambiental",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#D0A2AA",
            "letra": "J",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal9.pdf"
        },
        {
            "id": "10",
            "nombre": "Calle 26",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#CAB07C",
            "letra": "K",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal10.pdf"
        },
        {
            "id": "11",
            "nombre": "Carrera 10",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#00949C",
            "letra": "L",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal11.pdf"
        },
        {
            "id": "12",
            "nombre": "Carrera 7",
            "estado": "null",
            "comunidad": "0",
            "cliente": "null",
            "extension_icono": "null",
            "color": "#8A0079",
            "letra": "M",
            "ruta_esquema_pdf": "https://www.transmilenio.gov.co/info/transmilenio/media/RutasEsquemaTroncal12.pdf"
        },
        {
            "id": "13",
            "nombre": "TransMICable",
            "estado": "",
            "comunidad": "0",
            "cliente": "",
            "extension_icono": "",
            "color": "#808000",
            "letra": "T",
            "ruta_esquema_pdf": false
        }
    ],
    "STATUS": true
}
```