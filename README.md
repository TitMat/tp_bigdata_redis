# tp_bigdata_redis

## Installer redis:
sudo apt update  
sudo apt upgrade -y  
sudo apt install redis-server redis-tools -y  
redis-server --version

## Gestion de l'état de redis:

### Dans le terminal:

#### Demarrer redis
- sudo systemctl start redis-server

#### Entrer dans l'environnement redis
- redis-cli


### Dans un compteneur docker:

#### Demarrer redis
- docker run -d --name redis -p 6379:6379 redis:latest

#### Entrer dans l'environnement redis du conteneur:
- docker exec -it redis redis-cli
