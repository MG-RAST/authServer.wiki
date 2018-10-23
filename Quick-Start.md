Starting authServer services

Required:
- docker
- git

1. Start environment ```docker-compose up```
2. Initialize database 

  a. Copy schema into container

     ```docker cp ./dbsetup.mysql  authserver_auth-db_1:/local/dbsetup/mysql```
  b. Load schema  
   
     ```bash docker exec authserver_auth-db_1 bash
        mysql -u AUTHUSER -p < /local/dbsetup.mysql``` 


