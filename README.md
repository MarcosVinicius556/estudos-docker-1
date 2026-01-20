🚢 Passo a passo para configurar o primeiro projeto com Docker

Este guia descreve os passos básicos para criar e configurar um projeto Docker, desde a criação do Dockerfile até a geração da imagem.

📁 1. Criando o Dockerfile

Na raiz do projeto, crie um arquivo chamado:

Dockerfile


💡 Dica (opcional): instale a extensão Docker no VS Code para obter autocomplete, lint e destaque de sintaxe.

🧱 2. Estrutura básica de um Dockerfile

O Dockerfile define como a imagem será construída. Abaixo estão as principais instruções utilizadas:

🔹 FROM

Define a imagem base, incluindo a plataforma e o sistema operacional.

FROM node:alpine

🔹 COPY

Responsável por copiar arquivos ou diretórios do projeto local para dentro da imagem.

COPY <origem-local> <destino-na-imagem>


Exemplo:

COPY . /app

🔹 WORKDIR

Define o diretório padrão onde os comandos seguintes serão executados.

WORKDIR /app

🔹 CMD

Especifica o comando (ou lista de comandos) que será executado quando o container for iniciado.

CMD ["node", "app.js"]


⚠️ O CMD é executado somente quando o container sobe, não durante o build da imagem.

🏗️ 3. Construindo a imagem Docker

Após criar o Dockerfile, execute o comando abaixo no diretório do projeto:

docker build -t nome-do-projeto .

🔍 Explicando o comando:

docker → comando base do Docker

build → cria uma imagem

-t → define uma tag (nome da imagem)

. → indica que o build será feito a partir do diretório atual

📦 4. Listando as imagens criadas

Para verificar se a imagem foi criada corretamente:

docker images


Isso exibirá todas as imagens disponíveis no ambiente local.

✅ Pronto! Com isso, seu primeiro projeto Docker já está configurado e pronto para ser executado em um container.