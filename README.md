# docker-python
Docker compose to up python app


### using an app : 
#### store :
```bash 
curl localhost:8000/api/v1/users -X POST -d '{"firstName":"John","lastName":"Cena"}' --header "Content-Type: application/json"
```
#### get :
```bash 
curl localhost:8000/api/v1/users/1
```


