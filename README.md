# 🎬 HÁGHÀBÊÖH — Catálogo de Filmes e Séries

Aplicação mobile desenvolvida para a AVP2 da disciplina de **Desenvolvimento para Dispositivos Móveis**. O projeto permite organizar um catálogo pessoal de filmes e séries, oferecendo recursos de pesquisa, filtragem, gerenciamento de títulos e favoritos.

## 📖 Sobre o Projeto

O **HÁGHÀBÊÖH** é uma aplicação mobile para gerenciamento de um catálogo de filmes e séries. Com uma interface intuitiva e temática, o sistema permite cadastrar novos títulos, consultar informações, pesquisar conteúdos, aplicar filtros e organizar os favoritos.

Cada título possui um poster, nome, ano de lançamento e um ou mais gêneros, facilitando a identificação e organização dos conteúdos audiovisuais.

## ✨ Funcionalidades

### 🎞️ Catálogo

- Listagem dos filmes e séries cadastrados.
- Exibição dos posters e nomes dos títulos.
- Visualização dos gêneros de cada conteúdo.
- Consulta aos detalhes de um filme ou série.
- Ampliação dos posters para visualização em tela cheia.

### 🔎 Pesquisa

Pesquisa de títulos cadastrados utilizando os seguintes critérios:

- Nome do filme ou série.
- Gênero.
- Ano de lançamento.

### 🔍 Filtros e Ordenação

O catálogo oferece diferentes opções para organizar e visualizar os títulos:

- Favoritos.
- Título em ordem alfabética (A → Z).
- Título em ordem alfabética (Z → A).
- Gênero em ordem alfabética (A → Z).
- Gênero em ordem alfabética (Z → A).
- Mais recentes (ano de lançamento).
- Mais antigos (ano de lançamento).

### ➕ Cadastro de Filmes e Séries

Permite adicionar novos títulos ao catálogo, informando:

- Poster por URL de imagem.
- Poster enviado diretamente pelo dispositivo.
- Nome do filme ou série.
- Ano de lançamento.
- Um ou mais gêneros.

**Formatos de imagem aceitos:**

- JPG
- JPEG
- PNG
- WEBP

### ⭐ Favoritos

- Adicionar filmes e séries aos favoritos.
- Remover títulos dos favoritos.
- Visualizar os conteúdos favoritados por meio do filtro específico.

### 🗑️ Remoção de Títulos

- Excluir filmes e séries cadastrados no catálogo.

## 🖥️ Interface do Aplicativo

A interface utiliza uma identidade visual baseada em tons de ciano, amarelo e cores claras, com elementos que remetem ao universo cinematográfico.

### 🎞️ Tela Principal — Catálogo

Apresenta os filmes e séries cadastrados em cartões contendo seus respectivos posters, nomes, gêneros e um botão para consultar mais informações.

![Tela principal do catálogo](docs/images/catalogo.png)

### ℹ️ Detalhes do Título

Exibe informações individuais de um filme ou série, incluindo poster, gêneros e ano de lançamento. Também disponibiliza as opções de favoritar e excluir o título.

![Detalhes do filme ou série](docs/images/detalhes.png)

### 🔍 Filtros

Disponibiliza opções para filtrar os favoritos e ordenar os títulos por nome, gênero ou ano de lançamento.

![Opções de filtragem](docs/images/filtros.png)

### ➕ Cadastro de Novo Título

Permite cadastrar filmes e séries por meio do envio de um poster ou da utilização de uma URL de imagem, além do preenchimento das informações do conteúdo.

![Cadastro de filme ou série](docs/images/cadastro.png)

## 🛠️ Tecnologias Utilizadas

### 📱 Frontend — Aplicativo Mobile

- **React Native:** desenvolvimento da interface mobile.
- **Expo:** ambiente de desenvolvimento e execução da aplicação.
- **Expo Router:** gerenciamento de rotas e navegação.
- **TypeScript:** tipagem estática e organização do código.
- **React Hook Form:** gerenciamento e controle de formulários.
- **Zod:** validação de dados.
- **Axios:** comunicação com a API.
- **Expo Image Picker:** seleção de imagens do dispositivo.

### ⚙️ Backend — API

- **Node.js:** ambiente de execução JavaScript.
- **JSON Server:** disponibilização de uma API REST para gerenciamento dos dados.

### 🐳 Infraestrutura

- **Docker:** criação e execução dos ambientes isolados.
- **Docker Compose:** gerenciamento dos containers do backend e do aplicativo mobile.

## 📂 Estrutura do Projeto

```text
/
├── backend/
│   ├── Dockerfile
│   ├── db.json
│   ├── package.json
│   ├── server.js
│   └── src/
│       └── modules/
│
├── mobile/
│   ├── Dockerfile
│   ├── app/
│   ├── assets/
│   ├── components/
│   ├── constants/
│   ├── hooks/
│   ├── package.json
│   └── .env
│
├── shared/
│
├── docker-compose.yml
└── README.md
```

*Observação: a estrutura acima apresenta os principais diretórios do projeto. Outros arquivos e subdiretórios podem existir conforme a organização da aplicação.*

## 🚀 Como Executar o Projeto

Existem duas maneiras de executar o projeto: utilizando Docker ou iniciando o backend e o aplicativo mobile diretamente na máquina.

### 📋 Pré-requisitos

**Para execução local:**

- [Node.js](https://nodejs.org/) instalado.
- NPM instalado.
- [Expo Go](https://expo.dev/go) instalado no dispositivo mobile (caso utilize um celular físico).

**Para execução com Docker:**

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado e em execução.
- Docker Compose disponível.

### ⚙️ Configuração do Endereço da API

Antes de executar o projeto, configure o endereço de comunicação entre o aplicativo mobile e o backend.

No arquivo `mobile/.env`, defina:

```env
EXPO_PUBLIC_API_URL=http://192.168.0.6:3000
```

Substitua `192.168.0.6` pelo endereço IPv4 da máquina que está executando o backend, caso seja diferente.

Para descobrir o endereço IP no Windows, execute no PowerShell:

```powershell
ipconfig
```

Procure pelo endereço IPv4 da conexão de rede utilizada.

**Importante:** quando utilizar um dispositivo físico, o celular e o computador devem estar conectados à mesma rede local. O endereço informado precisa ser acessível pelo dispositivo.

### 🖥️ 1. Execução sem Docker

Nesta modalidade, o backend e o aplicativo mobile são iniciados separadamente.

#### 1.1. Iniciar o Backend

Abra um terminal na raiz do projeto e execute:

```bash
cd backend
npm install
npm run dev
```

O backend será iniciado na porta `3000`.

```text
http://localhost:3000
```

#### 1.2. Iniciar o Aplicativo Mobile

Abra outro terminal na raiz do projeto e execute:

```bash
cd mobile
npm install
npx expo start -c
```

Após iniciar o Expo, será possível executar a aplicação das seguintes maneiras:

- **Android:** pressione `a` para abrir no emulador Android.
- **iOS:** pressione `i` para abrir no simulador iOS, quando disponível.
- **Web:** pressione `w` para executar no navegador.
- **Dispositivo físico:** escaneie o QR Code utilizando o Expo Go.

O parâmetro `-c` limpa o cache do Expo antes de iniciar o ambiente de desenvolvimento.

### 🐳 2. Execução com Docker

O projeto também pode ser executado utilizando Docker Compose, que automatiza a criação e inicialização dos containers do backend e do aplicativo mobile.

#### 2.1. Configurar o Endereço IP

No arquivo `docker-compose.yml`, localize a variável:

```yaml
REACT_NATIVE_PACKAGER_HOSTNAME=192.168.0.6
```

Substitua o endereço pelo IPv4 da máquina que está executando o Docker, caso seja necessário.

Confira também se o arquivo `mobile/.env` está utilizando o mesmo endereço para acessar o backend.

#### 2.2. Construir e Iniciar os Containers

Na raiz do projeto, onde está localizado o arquivo `docker-compose.yml`, execute:

```bash
docker compose up --build
```

Esse comando realiza a construção das imagens e inicia os serviços definidos no Docker Compose.

Os serviços disponibilizam as seguintes portas:

| Serviço | Porta | Finalidade |
|---|---:|---|
| Backend | 3000 | API REST |
| Mobile | 8081 | Servidor de desenvolvimento Expo |

#### 2.3. Acessar a Aplicação

Após a inicialização dos containers:

- Backend: `http://localhost:3000`
- Expo: `http://localhost:8081`

Para utilizar a aplicação em um dispositivo físico, acesse o Expo Go e conecte-se ao servidor de desenvolvimento, utilizando o QR Code disponibilizado pelos logs do container mobile.

**Observação:** o dispositivo precisa conseguir acessar o endereço IP da máquina e as portas disponibilizadas pelo Docker.

#### 2.4. Outros Comandos do Docker

**Iniciar os containers em segundo plano:**

```bash
docker compose up -d
```

**Visualizar os logs dos serviços:**

```bash
docker compose logs -f
```

**Visualizar os logs de um serviço específico:**

```bash
docker compose logs -f backend
```

```bash
docker compose logs -f mobile
```

**Parar os containers:**

```bash
docker compose down
```

**Reconstruir as imagens após alterações nas dependências ou Dockerfiles:**

```bash
docker compose up --build
```

## 🎓 Propósito Acadêmico

Projeto desenvolvido como parte da avaliação AVP2 da disciplina de **Desenvolvimento para Dispositivos Móveis**, com o objetivo de aplicar conhecimentos relacionados ao desenvolvimento de aplicações mobile, construção de interfaces, gerenciamento de formulários, validação de dados e comunicação com APIs REST.

## 👨‍💻 Autor

### Leony Leandro Barros
