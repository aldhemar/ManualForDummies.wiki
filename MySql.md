* docker run -d --name {NOMBRE_CONTENEDOR} -p 3306:3306 -e MYSQL_ROOT_PASSWORD={CONTRASEÑA} mysql:5.6
* docker exec -it {NOMBRE_CONTENEDOR} mysql -u root -p