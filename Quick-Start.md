Starting authServer services

Required:
- docker
- git

1. Start environment ```docker-compose up```
2. Initialize database 
  
   ```docker exec -v ./dbsetup.mysql:/local/ authserver_auth-db_1 mysql < /local/dbsetup.mysql``` 