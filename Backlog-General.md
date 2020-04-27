# App Repo
[https://github.com/HeraWer/gvg_app](https://github.com/HeraWer/gvg_app)
# Api Repo
[https://github.com/HeraWer/gvg_api](https://github.com/HeraWer/gvg_api)
# Java FX (Backend) Repo
[https://github.com/HeraWer/gvg_backend](https://github.com/HeraWer/gvg_backend)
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
   - Pantalla on es mostrarà un mapa amb la ubicació de la oferta. Hi haurà una petita finestra amb tota la informació relacionada.
12. Botó per poder inscriure
   - Aquest botó tindra la funció per que el usuaris puguin fer una incripció a la oferta exposada en la pantalla noticies 
     i despres el admin d'aquesta noticia decidira quin d'aquests usuaris necesita per aquesta feina.

# Api
1. Crear Api.
   - Crearem una api en Node.js amb funcions de crear, eliminar, editar. On a través d'Heroku, podrem fer els métodes get o
     post a la base de dades allotjada en Mongo Atlas.
2. Crear serveis per la conexió a Heroku
   - Crearem serveis fent servir Node.js, els pujarem a Heroku per tenir una comunicació continua amb Mongo Atlas
3. Crear conexiones Request i Response
   - Crear endpoints per a cada request: insertar, eliminar, modificar i consultar dades. Tenint en compte que cada request té un tipus diferent de métode (POST,GET,PUT).
# Desktop
1. Login:
   - Fer interficie per a iniciar la sessió, el programa detectarà el rol a partir de l'usuari.
2. Registres.
   - Fer interficie de típic formulari per a registrar-te. 
   - Fer interficie (només per a managers) per validar registres
3. Perfils.
   - Fer interficie on es mostri un perfil seleccionat.
   - Implemetar buscador de perfils amb funcio de filtre per rols.
4. News Feed.
   - Fer interficie per a veure i/o publicar notícies. 
5. Ofertes.
   - Fer interficie amb les ofertes llistades o al mapa. A les dues es veurà la informació de la oferta en concret.
   - Possibilitat d'inscripció per al Staff.
   - Possibilitat d'acceptar o declinar inscripcions per als Managers.
6. Calendari
   - Fer interficie per a definir horaris d'indisponibilitat.
   - Fer interficie de calendari mostrant les feines a las que l'usuari està isncrit i/o a les que es pot inscriure.
   - Implementar possibilitat de crear events al calendari i publicar horaris (Només managers).
7. Configuració general  
   - Fer interficie amb configuració típica com notificacions, ubicació, etc.
   - Implementar opció de tancar la sessió.

# Diagrama de desplegament del sistema

![](https://fotos.subefotos.com/f4a2003aac53638b2ebbcc13180e952fo.png)

# WireFrames App
https://www.figma.com/file/m7rvMmvkge1C6lfVqZIzqf/Intercruises-App?node-id=0%3A1

# WireFrames Desktop
https://www.figma.com/file/wFK9sE1prrV0acUv417KuZ/Intercruises-Desktop?node-id=0%3A1

