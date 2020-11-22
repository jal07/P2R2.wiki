# Descripción
Este wiki le permitirá conocer detalladamente el funcionamiento y estructua del ServidorHTTP.java

***

# Historias de usuario requeridas:
* SW-004 Creación de un código capaz de mantener la comunicación 
* SW-005 El servidor tiene la capacidad de utilizar el protocolo HTTPS
* SW-006 El servidor responde con el DOM de la URL que solicita acceso por el puerto 8080
* SW-007 Se debe validar el certificado de SSL

***

# Análisis del código
### Se realizan la importaciones requeridas
* import java.io.BufferedReader;

### Esta sección crea la comuncación y trabaja con el protocolo HTTPS

/**
 * Esta clase tiene la capacidad de crear un servidor HTTPS para responder una solicitud Post
 * 
 * @author Jonathan Avendaño Leiva
 */

public class ServidorHTTPS {
   public static void main(String[] args) {
      try {
         // Carga del fichero que tiene los certificados de los servidores en
         // los que confiamos.
         InputStream fileCertificadosConfianza = new FileInputStream(new File(
               "C:\\Program Files\\Java\\jre1.8.0_271\\lib\\security\\cacerts"));
         KeyStore ksCertificadosConfianza = KeyStore.getInstance(KeyStore
               .getDefaultType());
         ksCertificadosConfianza.load(fileCertificadosConfianza,
               "changeit".toCharArray());
         fileCertificadosConfianza.close();
         
         System.out.println("ESTABLECIENDO CONEXION... PUERTO: 8080 ...");

         // Ponemos el contenido en nuestro manager de certificados de
         // confianza.
         TrustManagerFactory tmf = TrustManagerFactory
               .getInstance(TrustManagerFactory.getDefaultAlgorithm());
         tmf.init(ksCertificadosConfianza);

         // Creamos un contexto SSL con nuestro manager de certificados en los
         // que confiamos.
         SSLContext context = SSLContext.getInstance("TLS");
         context.init(null, tmf.getTrustManagers(), null);
         SSLSocketFactory sslSocketFactory = context.getSocketFactory();
         
         System.out.println("VERIFICANDO CERTIFICADO ...");

         // Abrimos la conexión y le pasamos nuestro contexto SSL
         URL url = new URL("https://www.nasa.gov/");
         URLConnection conexion = url.openConnection();
         ((HttpsURLConnection) conexion).setSSLSocketFactory(sslSocketFactory);
         
         System.out.println("IMPRESIÓN DE LA PÁGINA OBTENIDA EN LA CONEXION SEGURA VERIFICADA...");

         // Ya podemos conectar y leer
         conexion.connect();
         InputStream is = conexion.getInputStream();
         BufferedReader br = new BufferedReader(new InputStreamReader(is));
         char[] buffer = new char[1000];
         int leido;
         while ((leido = br.read(buffer)) > 0) {
            System.out.println(new String(buffer, 0, leido));
         }
         System.out.println("CONEXIÓN FINALIZADA ...");
      } catch (MalformedURLException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      } catch (IOException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      } catch (KeyStoreException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      } catch (NoSuchAlgorithmException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      } catch (CertificateException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      } catch (KeyManagementException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      }
   }
}
