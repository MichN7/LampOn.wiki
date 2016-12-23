Welcome to the LampOn wiki!


Introducción 
	En este documento vamos a dar información general acerca de la estructura que compone la aplicación de forma que el usuario se familiarice con ella y sobre todo que sea capaz de orientarse a la hora de realizar modificaciones o ampliaciones en la herramienta.

Estructura de Light Up
	La aplicación se encuentra dividida en tres partes diferenciadas. Por un lado tenemos la función de encender y apagar, alarmas y redes sociales. Las cuales cuentan con un funcionamiento distinto cada una, teniendo en común la comunicación con la lámpara.
	
2.1 Estructura de la función alarmas y base de datos

En onCreate():
Build.Version.SDK_INT < Build.VERSION_CODES.LOLLIPOP
Comprueba con que android está corriendo el dispositivo                móvil. Y dependiendo de la versión lanza un layout diferente.

cal.set(Calendar.MINUTE, alarm_timepicker.getCurrentMinute());
Toma los valores que en ese momento están en el TimePicker.

String hora_string = String.valueOf(hora+” : “+minutos);
Toma los valores antes tomados del TimePicker y son convertidos a String para mostrarlos en un Toast anunciando la hora de la alarma.

alarm_Manager.set(AlarmManager.RTC_WAKEUP, cal.getTimeInMillis(), pending_intent);
Se prepara un PendingIntent con el Intent anterior para posteriormente mandarlo al AlarmManager, el cual es un service que se encarga de administrar las alarmas tanto activas como inactivas.

Alarm_Receiver.java
En esta clase extendemos de BroadcastReceiver que se utiliza al
momento de registrar un evento, en este caso la alarma que lanza
el AlarmManager.

RingTonePlayingService.java
En esta clase tomamos el valor del intent que la clase
Alarm_Receiver.java nos mandó.

setNotification()
En este método se crea la notificación que se manda cada vez que se
enciende una alarma.

          dbconeccion.insertarDatos(titulo,hora_string,Dias);
Se mandan los valores: Titulo, Hora y Día al administrador de la  
base de datos para que cree el campo en dicha base de datos.

db.coneccion.deleteData(member_id);
Funciona para la eliminación de alarma, capturando un item.

DbHelper.java
clase que contiene las sentencias SQL necesarias para poder crear y              
manejar la base de datos.

                     private static final String CREATE_TABLE. <DbHelper.java>
          String en el cual se guarda la sentencia en SQlite para crear la base de        
          datos la primera vez que se descarga la aplicación.

                    public void onCreate(SQLiteDatabase db) <DbHelper.java>
                    Método de la clase que extiende de SQLiteOpenHelper, el cual se       
	         encarga de crear la base de datos con el String CREATE_TABLE antes       	         mencionado.

                    db.execSQL(CREATE_TABLE) <DbHelper.java>
                    Método que se encarga de ejecutar sentencias SQL.

                    public void onUpgrade(db, int oldVersion, int  newVersion)
                    método  que se encarga de actualizar la base de datos, reemplazando  
	         la versión vieja por la versión nueva con los nuevos cambios hechos por 
	         el usuario.

	        SQLControlador.java
	         clase que contiene los métodos para administrar la base de datos   
                    (leer, modificar y eliminar) datos así como abrir y cerrar la base de 
	         datos.

                  public SQLControlador abrirBaseDeDatos()
	        este método se encarga de abrir la base de datos para empezar a             
	        usar.
                  public void cerrar() 
	       este método cierra la base de datos una vez que ya se realizó la   
  	       consulta deseada.
       public void insertarDatos(String Titulo,String Hora,String Dia) 

       Método se encarga de tomar los datos que se desean insertar e
       ingresarlos a la base de datos.

       public Cursor leerDatos()
       Método que permite hacer una consulta de un Dato que ya fue ingresado  
       a la base de datos.

       public int actualizarDatos(long AlarmID, String Titulo) 

        Método que permite actualizar datos que ya existían dentro de la 
        base de datos por datos nuevos.
       public void deleteData(long AlarmID) 

        Método que permite borrar datos que ya fueron ingresaron en la
        base de datos.

	2.2 Estructura de la función redes sociales

		setUpFacebookButton()
		Método utilizado para la función que maneja el ingreso a facebook
 		incluyendo la conexion a la base de datos para obtener el nombre y la
imagen de perfil del usuario. 
Nota: Para más información consultar la documentación oficial en Facebook Developers

setUpTwitterButton()
Método utilizado para el procesamiento de datos al utilizar el botón de log in de twitter.
Nota: Para más información consultar la documentación oficial en Twitter Developers

onActivityResult()
Método que controla los datos enviados por los métodos anteriores para el funcionamiento correcto del activity.	
		Además se ha utilizado Fabric, plug-in utilizado para la creación de el
set-up de twitter.

	2.3 Estructura de la función notificaciones

		Se ha utilizado la clase NotificationListener Service, contenedora
de dos métodos importantes para la aplicación:

			OnPostedNotification()
			Método encargado de recibir las notificaciones como un
objetos del action bar y enviarlos por medio de un
broadcast receiver para así lograr el prendido de la lámpara.

OnRemovedNotification()
			Método encargado de recibir las notificaciones como un
objetos del action bar y enviarlos por medio de un
broadcast receiver para así lograr el apagado de la lámpara.

Nota: Para más información consultar la información oficial en Android Developers.


	2.4 Estructura de la función encendido/apagado & bluetooth


checkBTState()
Verifica si el dispositivo Android tiene bluetooth con compatibilidad, en seguida revisa si está activado, de no ser así, lanza un Intent para activarlo.

2.5 Conexión con Bluetooth

para realizar esta conexión con el dispositivo bluetooth conectado al circuito del arduino, la aplicación necesita crear un objeto tipo BluetoothDevice, al cual se le envía como parámetro la dirección mac del dispositivo.
En seguida debe crearse un canal de comunicación, este es un BluetoothSocket  al cual debemos enviar como parámetro un UUID que es un identificador único para el servicio Bluetooth de la aplicación.
sendData()
Cuando están emparejados los dispositivos creamos un OutputStream para enviar información al Bluetooth esclavo, para el envío se utiliza el método del OutputStream.write() 
