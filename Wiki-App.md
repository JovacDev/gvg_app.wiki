# Proyecto Intercruises
- Centre: Institut Esteve Terrades i Illa.
- Cicle: Desenvolupament d'aplicacions multiplataforma.
- Inici: 19 de febrer de 2020
- Final: 25 de març de 2020
# Moduls professionals implicats
- MP06 Accés a dades.
- MP07 Desenvolupament d'interfíces
- MPDUAL Programació multimèdia i dispositius mòbils.
- MP09 Programació de serveis i processos.

# Alumnes implicats
- Adrian Gonzalez Camacho
- Jonatan Valle Corrales
- Joan Gomez Pasos

# Descripció
Aquest projecte tracta de millorar tota mena de gestió i relació que hi ha entre els empleats a l'hora de d'acceptar un treball o de desenvolupar un de ells, a partir d'una App.

# Bases de dades
1. Diagrama de base de dades (1 hora)
2. Crear la base de dades amb les seves collections. (2 hores)

![](https://fotos.subefotos.com/4d172deb1a361db8d9145c06fd87cfe1o.png)

# App Movil
1. Crear projecte Cordova amb Materialize. (1 hora)
   - Fer els ordres pertinents per crear un projecte amb cordova i adjuntar el materialize
2. Pantalla login. (2 hores)
   - Fer una pantalla on pots posar el teu usuari i la teva contraseña per poder inicia sessió.
   - Mirar si hi ha la necesitat de fer un login per el compte de google.
3. Verificar l'inici de sessió per la API. (5 hores)
   - Controlar per la API amb peticions que l'inici de sessió es correcte.
4. Crear pantalla menu. (4 hores)
   - Pantalla on es trobara tota la navegació de la aplicació. On podras accedir al xat, perfil, calendari, mapa, ofertes.
5. Botons amb els diferens enllaços o consultes per la API. (3 hores)
   - Son el bottons que tindra el menu que he especificat abans.
6. Crear pantalla noticies, rebra diferentes events. (2 hores)
   - Pantalla on habra noticies diaries de ofertes noves on el treballadors podran veure per subscriure.
   - Aquestes ofertes el usuari les pot filtrar per rol, es a dir, que un usuari cuiner pot tenir unicament ofertes de 
     cuiner per la seleccio de filtratge que te agafa, encara que si vols pot veure totes les ofertes que hi ha.
7. Crear pantalla de informació personal on podra modificar unicament la contrasenya. (2 hores)
   - Pantalla on trobarem el nom, cognoms, any de naixament, posicio de treball, etc. En aquesta pantalla tambè estara la
     contrasenya on sera l'unic que l'usuari podra cambiar.
8. Crear pantalla calendario (Google Calendar). (4 hores) 
   - Implementar la api de Google Calendar per fer una pantalla on surtira tots el events o programació d'horaris
     programada per el supervisor.
9. Crear pantalla chat. (6 hores)
   - Pantalla on trobarem el xat on tindrem el els xats per poder parlar amb companys de treball per poder tenir una
     comunicació urgent a l'hora de treballar i tambe amb el nostre supervisor per si te que donar qualsevol indicació.
   - El xat amb admin unicament estara disponible una vegada inscrit a la oferta, per si aquest usuari té algun dubte
     o si aquest usuari ja es un treballador de la oferta o si aquest usuari te com amic al admin amb anterioritat.
10. Crear pantalla ajustes. (3 hores)
   - Pantalla on es trobaran totes les opcions per rebre notificacions de diferentes punts de la aplicació.
11. Crear ubicació mapa tareas (Google Maps). (10 hores) 
   - Mapa on es trobaran els punts de treball on te que anar el treballador aixi sempre s'habra con estar en cada moment
     si es te que moure o qualsevol cosa.
12. Botó per poder inscriure
   - Aquest botó tindra la funció per que el usuaris puguin fer una incripció a la oferta exposada en la pantalla noticies 
     i despres el admin d'aquesta noticia decidira quin d'aquests usuaris necesita per aquesta feina.

# Api
1. Crear Api.
   - Crearem una api en Node.js amb funcions de crear, eliminar, editar. On traves de heroku podrem fer els metodes get o
     post frent a la base de dades allotjada en Mongo Atlas.
2. Crear serveis per la conexión a Heroku
   - Crearem serveis amb Node.js on pujarem a Heroku per tenir una comunicació continua amb Mongo Atlas
3. Crear conexiones Request i Response
   - Graciés a l'eina de Postman podrem fer diferents request per testejar les conexion de get i post que utilitzarem
     durant el projecte.

# Desktop
1. Crear interfaces calendari.
   - Creem una interfaç on els managers puguin organitzar els calendaris dels treballadors: afegir horaris, díes festius etc.
2. Crear interface messatge en el NewsFeed.
   - Creem una interfaç per a que els managers puguin escriure notícies / es generin automáticament.
3. Crear interface ver empleado.
   - Gestió de usuaris, rols, grups etc.
4. Crear login per a manager.
   - Creem un form amb opció de registrar-se, logejar-se i recuperar la contrasenya si l'usuari l'ha oblidat.
5. Crear secció de settings.
   - Secció on podrás ajustar parámetres de l'aplicació tipus: activar/desactivar notificacions.

# Diagrama de desplegament del sistema

![](https://fotos.subefotos.com/f4a2003aac53638b2ebbcc13180e952fo.png)

# WireFrames App
https://www.figma.com/file/m7rvMmvkge1C6lfVqZIzqf/Intercruises-App?node-id=0%3A1

# WireFrames Desktop
https://www.figma.com/file/wFK9sE1prrV0acUv417KuZ/Intercruises-Desktop?node-id=0%3A1
