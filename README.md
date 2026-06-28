# Load Balancer com NGINX e Flask

Este projeto e uma implementacao pratica de um balanceador de carga (Load Balancer) utilizando o NGINX como proxy reverso para distribuir o trafego entre tres instancias independentes de uma API web feita em Python/Flask.

Toda a infraestrutura e orquestrada utilizando Docker e Docker Compose.

## Tecnologias Utilizadas

- **[Docker & Docker Compose](https://www.docker.com/)**: Para conteinerizacao e orquestracao dos servicos (NGINX e as 3 instancias Flask).
- **[NGINX](https://nginx.org/)**: Servidor web atuando como Proxy Reverso e Balanceador de Carga.
- **[Python 3.10 (Alpine)](https://www.python.org/)**: Imagem leve do Python para rodar as aplicacoes backend.
- **[Flask](https://flask.palletsprojects.com/)**: Microframework web em Python utilizado para simular os servidores de backend.

## Como Subir e Testar o Projeto

1. **Subir os containers**
   Na raiz do projeto (onde esta o `docker-compose.yml`), execute o comando:
   ```bash
   docker compose up -d
   ```
   Isso fara o download das imagens necessarias (se nao existirem) e iniciara os 4 containers (1 NGINX + 3 Flask) em segundo plano.

2. **Testar o Balanceamento de Carga**
   Abra seu navegador ou utilize ferramentas como `curl` ou PowerShell. A aplicacao esta exposta na porta `8081`.

   Se usar PowerShell, voce pode simular multiplos acessos rapidos para ver o balanceamento acontecendo:
   ```powershell
   for ($i=1; $i -le 10; $i++) { Invoke-RestMethod -Uri http://localhost:8081/ }
   ```
   *Voce notara que a resposta vai se alternando entre "Este e o servidor 1", "Este e o servidor 2" e "Este e o servidor 3".*

3. **Recarregar o NGINX sem Downtime**
   Se voce alterar o arquivo `nginx/nginx.conf` (como por exemplo, alterar os "weights" ou o algoritmo de balanceamento), voce nao precisa derrubar o ambiente. Basta recarregar as configuracoes do NGINX rodando:
   ```bash
   docker compose exec nginx nginx -s reload
   ```

4. **Derrubar o ambiente**
   Para parar e remover os containers gerados:
   ```bash
   docker compose down
   ```

## O Que Aprendi com Este Projeto

A construcao deste projeto proporcionou aprendizados fundamentais sobre infraestrutura web e conteinerizacao:

- **Proxy Reverso e Balanceamento de Carga**: Entendi como o NGINX pode ser posicionado na frente de aplicacoes backend para interceptar requisicoes e distribui-las, melhorando a disponibilidade e resiliencia da aplicacao.
- **Diretivas `upstream` no NGINX**: Como configurar um grupo de servidores de backend e aplicar algoritmos de balanceamento. Por padrao, utilizei o Round Robin (onde as requisicoes sao distribuidas igualmente em sequencia), mas explorei como seria configurar pesos (`weight=3`) e entendi a teoria de outros algoritmos como Least Connections (`least_conn`).
- **Redes no Docker Compose**: Aprendi que o Docker Compose cria automaticamente uma rede bridge interna isolada. Dentro dessa rede, os containers nao precisam saber o IP uns dos outros; eles conseguem se comunicar apenas pelo nome do servico declarado no `.yml` (ex: `server1`, `server2`). E por isso que o `nginx.conf` pode simplesmente apontar para `http://server1:5001`.
- **Zero Downtime Reload**: Como atualizar as configuracoes do NGINX "em tempo real" executando `nginx -s reload` dentro do container em execucao, sem precisar interromper o trafego dos usuarios ativos.
- **Port Binding em Containers**: Diferenciar a interface de loopback (`127.0.0.1`) da interface generica (`0.0.0.0`). Entendi que para o Flask receber trafego vindo de fora do seu proprio container (vindo do container do NGINX), ele precisa escutar obrigatoriamente em `0.0.0.0`.
