## Instalar Issabel en máquina virtual
- Instalar dependencias en CentOS

`yum install httpd mariadb-server php php-mysqlnd php-gd php-pear php-mbstring php-xml`

- Se activa el servicio httpd

`systemctl start httpd`

`systemctl enable httpd`

- Se activa el servicio mariadb

`systemctl start mariadb`

`systemctl enable mariadb`

_Comprobar el estado_

`systemctl status mariadb`

- Se asignan permisos de escritura

`chmod +x issabel4-netinstall.sh`

- Se ejecuta el script

`./issabel4-netinstall.sh`

Realizar las siguiente acciones

![image](https://github.com/user-attachments/assets/b247b4a1-ac11-4c35-897f-165280ee5e35)

![image](https://github.com/user-attachments/assets/413e36d1-3a1d-4fd7-82cf-7b0434e02c1e)

![image](https://github.com/user-attachments/assets/e4ef33b5-6db7-475b-bb5b-8b367f824401)

_Comenzará la instalación y luego se reiniciará la máquina_

![image](https://github.com/user-attachments/assets/682a8abd-8146-486a-ab59-829b3869ff25)

