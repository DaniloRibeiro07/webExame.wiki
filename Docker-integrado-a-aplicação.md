O docker é uma das melhores formas de desenvolver uma aplicação que consiga ser executada em multiplas maquinas. 

Toda a aplicação é integrada através de serviços dockers, vamos entender melhor os scripts citados anteriormente.

# Script para executar a aplicação

Resumidamente, precisamos de uma forma para rodar o back end ruby, o banco de dados PostgreSQ, o executor de jobs Sidekiq e o gerenciador de filas redis.

Para isso há os seguinte script:

```sh
docker network create web-exame-net 
``` 

este script cria uma rede de network interna no docker, que serão utilizadas pelos serviços a seguir

```sh
docker run \
       --rm \
       --name PGExame \
       -d \
       -v webExameBD:/var/lib/postgresql/data \
       -e POSTGRES_PASSWORD=admin \
       -e POSTGRES_USER=admin \
       -e POSTGRES_DB=db \
       --network=web-exame-net \
       postgres:13.16
``` 

este script cria o serviço postgres, define o nome do container como PGExame para ser acessível facilmente via rede pelos demais containers, define o volume onde será armazenado fisicamente no dispositivo host, variáveis de ambiente da aplicação e execução do serviço em segundo plano (-d) 

```sh
docker run \
       -d \
       --rm \
       --name redis \
       --network=web-exame-net \
       redis/redis-stack:latest
```
Este script cria o serviço redis, com informações já especificadas faladas anteriormente.

```sh
docker run \
       --rm \
       --name sidekiq \
       -d \
       -w /app \
       -v $(pwd):/app \
       -v rubygems:/usr/local/bundle \
       --network=web-exame-net \
       -e REDIS_URL=redis://redis:6379/0 \
       ruby:3.2.5 \
       sh -c "bundle install && sidekiq -r ./app/jobs/import_csv_job.rb"
```
Este script cria o serviço do sidekiq. Basicamente, esse serviço liga o executor de jobs sidekiq e começa a analisar e executar os jobs a partir da fila gerada no Redis. É por isso que há uma variável de ambiente com a url do redis, para o sidekiq acessar a porta do container redis.


```sh
docker run \
       --rm \
       --name rubyWebExame \
       -it \
       -w /app \
       -v $(pwd):/app \
       -v rubygems:/usr/local/bundle \
       -p 4567:4567 \
       --network=web-exame-net \
       -e REDIS_URL=redis://redis:6379/0 \
       ruby:3.2.5 \
       sh -c  "bundle install && puma -p 4567"
```
Esse é o ultimo e o responsável por fazer a integração por portas entre host e containers. É o serviço do backend ruby, que inicia instalando as dependências e executando o puma, com volumes da ruby gem e do root path do projeto e redirecionamento de portas entre o container e host, para que o host possa vê a aplicação fora do container. 