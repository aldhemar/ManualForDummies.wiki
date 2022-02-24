docker commit -m "Update Image" jeruth aldhemar/retailcustomsolution:jeruth

docker push aldhemar/retailcustomsolution:lindcorp

docker exec lindcorp ls /var/opt/mssql/data

docker exec rms mkdir /var/opt/mssql/data/bk

docker cp  C:/Developer/Ceibos.bak  fernandez:/var/opt/mssql/bk/Ceibos.bak 

docker run --name rms -e 'ACCEPT_EULA=YES' -e 'SA_PASSWORD=Retailcs50*' -e 'TZ=America/Lima' -p 2501:1433 -d aldhemar/retailcustomsolution:rms


---------
 net stop winnat
 net start winnat