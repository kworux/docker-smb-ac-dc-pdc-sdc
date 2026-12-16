# docker-smb-ac-dc-pdc-sdc

- Iniciar la instalación con el script requiered_dir.sh

- El controlador de dominio pimario aloja en una carpeta (path:/var/lib/samba/desktop/) la imagen (wallpaper.jpg) que servirá como fondo de pantalla, (por defecto) para las estaciones de trabajo unidas al dominio una vez creadas las políticas de grupos (GPO). Es necesario guardar la imagen en dicha carpeta antes de crear la política (por motivos obvios)


################### Run init_setup.sh ################################
Una vez ejecutando los contenedores para el servicio de controlador de dominio primario y secundario, corremos el script init_setup.sh, el cual realizará las siguientes operaciones:
Siguiendo en orden:

1 Controlador de dominio primario

- Actualizará las zonas del servicio DNS para estar ajustadas a la LAN
- Creará la zona rebarse DNS para la red LAN definida.
- Se creará un registro PTR del lado del HOST que se ejecute el script

###################### ACTIVAR TLS EN SAMABA  ############################
- Verificar que los certificados y llave se encuentren en los directorios registrados en el smb.conf
- Verificar: Los permisos de los certificados deben ser de 0644 y la llave deberá tener un valor de 0600; si no, no funcionará Samba ni podrá conectarse al los servicios LDAP por el puerto 636.
- Mantener el servidor Samba sin requerir autenticación fuerte: (ldap server require strong auth = no), para que los servicios externos se puedan conectar a través de LDAP sin problemas

  ##################### ACCIONES A EJECUTAR EN EL SERVIDOR HOST ANFITRION DEL CONTENEDOR ########
                 ### En caso de el alpine ###
                 - apk add --update --allow-untrusted --no-cache --purge -uU rsync
                 - crontab -e y anador lo siguiente 
                 59 23 * * * rsync -XAavz --chmod=775 --delete-after  --progress --stats  /var/containers/smb-ad-dc/var/lib/samba/sysvol/ root@10.10.2.3:/var/containers/smb-ad-dc/var/lib/samba/sysvol/ 2>&1
		 - samba-tool ntacl sysvolcheck
		 -samba-tool ntacl sysvolreset
                                  
                 ### En caso de el debian
		#apt-get update
		#apt install rsync -y
		#echo "*/5 * * * * rsync -XAavz --chmod=775 --delete-after  --progress --stats  /var/containers/smb-ad-dc/var/lib/samba/sysvol/ root@10.10.2.3:/var/containers/smb-ad-dc/var/lib/samba/sysvol/ 2>&1" >> /etc/crontab
		#samba-tool ntacl sysvolcheck
		#samba-tool ntacl sysvolreset
		
		
		Instalacion Docker Para Windows de WSL y Docker Desktop

################################ Perfiles Moviles para samba ####################

1) Crear directorio con permisos 777, ejemplo: /home/samba/profiles
   
   logon path = \\%L\profiles\%U

   path = /home/samba/profiles 
   read only = no
   store dos attributes = yes
   browseable = no
   create mask = 0600
   directory mask = 0700
   csc policy = disable

##################################################################################
		

1 - Habilitar la característica WSL 2 en win:

Abre PowerShell como administrador y ejecuta:

        dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

2 - Instalar Docker Desktop (Va a pedir reiniciar, lo hacemos, y si auto inicia posiblemente de un error, lo cerramos)

3 - Instalar wsl_update_x64 

 En este enlace se puede encontrar https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi 



  4 - Definir predeterminada WSK

Abra PowerShell y ejecute este comando para establecer WSL 2 como versión predeterminada:
     
   wsl --set-default-version 2

5 - (Opcional) Ir a C:\Users\USUARIOWIN2\.docker y editar el daemon.json, poner esto: 

En la config que me pasaron viene con 8 pero por experiencia y para redes lentas, yo el valor de los concurrent downloads lo pongo en 4.

Copiar
+
+
        "max-concurrent-downloads": 8,
        "registry-mirrors": [
                "https://docker.uclv.cu"
        ]
}
