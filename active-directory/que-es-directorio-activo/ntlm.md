# NTLM

<a href="https://blogs.msdn.microsoft.com/chiranth/2013/09/20/ntlm-want-to-know-how-it-works/" target="_blank"><mark style="color:$success;">La autenticación NTLM</mark></a> se utiliza cuando un cliente se autentica ante un servidor por dirección IP (en lugar de por nombre de host), o si el usuario intenta autenticarse en un nombre de host que no está registrado en el servidor DNS integrado con Active Directory. Asimismo, las aplicaciones de terceros pueden optar por usar autenticación NTLM en lugar de Kerberos.

El protocolo de autenticación NTLM consta de siete pasos:

<figure><img src="../../.gitbook/assets/Neon NTLM Authentication Flow Animation.gif" alt=""><figcaption></figcaption></figure>

En el primer paso, el equipo calcula un hash criptográfico, llamado _hash NTLM_, a partir de la contraseña del usuario. A continuación, el equipo cliente envía el nombre de usuario al servidor, que devuelve un valor aleatorio llamado _nonce_ o _challenge_. El cliente entonces cifra el nonce utilizando el hash NTLM, ahora conocido como _response_ (respuesta), y lo envía al servidor.



El servidor reenvía la respuesta junto con el nombre de usuario y el nonce al controlador de dominio. La validación la realiza entonces el controlador de dominio, ya que este ya conoce el hash NTLM de todos los usuarios. El controlador de dominio cifra el propio nonce con el hash NTLM del nombre de usuario proporcionado y lo compara con la respuesta que recibió del servidor. Si ambos son iguales, la solicitud de autenticación se realiza con éxito.

