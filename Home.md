Welcome to the g2-reto2-2019-02-mati-g2 wiki!
# Experimentos de Disponibilidad y Seguridad

### Descripción
El experimento consta de dos partes
* Disponibilidad: para este caso nuestro punto de sensibilidad consta en probar que se generen facturas en la caja en ambiente desconetado, para lo cual se baso en una arquitectura cliente servidor donde el cliente esta desarrollado totalmente con componentes web y el almacenamiento de la información se realiza localmente, por medio de la IndexDb.

 para ejecutar el experimento puede copiar el zip CajaOfline y desplegarlo en un contenedor web estatico o directamente abrirlo desde el folder

* Seguridad: en el caso de seguridad y guiados por los ASRs que especificamos como los más críticos se definió que el experimento estaba encaminado a demostrar si se pude garantizar al 100% que los datos que se regstran de una factura en la base de datos centralizada del sistema son Integros, por lo que se debía rechazar los datos que hubieran sufrido alteraciones durante la comunicación entre las cajas y (cliente web) y el end point del lado del servidor.

para ejecutar el experimento se debe:
 1. descomprimir el archivo POSServerServiceMaven este proyecto es un proyecto mavn por lo que se be construir con un maven ya sea desde la consoloa de comandos o en un ID como Netbeas, esta última es la recomendada ya que integra el servidor de aplicaciones.
2. para realizar el experimento se necesita el cliente web, este deb ser ejecutado en GoogleChrome y se debe instalar y activar el plugin Allow CORS: Access-Control-Allow-Origin.
3. Par simular la alteración de la información se valio de la herramienta postman. para lo cual se debe valer de los siguientes servicios expuestos por el servidor 
* http://<aplicationserverUrl>/POSServerServiceMaven-web/POSService/invoiceService/key : genera un string con el id de la llave separado por "-" del valor de la llave
* http://<aplicationserverUrl>/POSServerServiceMaven-web/POSService/invoiceService/ChekSum?keyid=n&data=xx: servicio get que genera el checsum de una cadena de texto (data) dado un id (keyid) de llave
*http://localhost:8080/POSServerServiceMaven-web/POSService/invoiceService/CreateInvoice : servicio post que almacena la informacion de la factura en el servidor, se debe consultar con postman en donde se deben incluir las cabeceras "CheckSum" con el valor del checksum calculado para los datos y "KeyId" con el valor del id de la llave con el que se calculo el checksum, finalmente el cuerpo del mensaje de se de tipo text/plain

