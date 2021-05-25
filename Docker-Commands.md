docker commit -m "Update Image" jeruth aldhemar/retailcustomsolution:jeruth

docker push aldhemar/retailcustomsolution:lindcorp

docker exec lindcorp ls /var/opt/mssql/data

docker cp  C:/Developer/Ceibos.bak  fernandez:/var/opt/mssql/bk/Ceibos.bak 


docker run --name jeruth -e 'ACCEPT_EULA=YES' -e 'SA_PASSWORD=Retailcs50*' -e 'tz=Lima/America' -p 2501:1433 -d aldhemar/retailcustomsolution:jeruth


---------
 net stop winnat
 net start winnat