# Portal de Notícias PBE 📰
O objetivo foi transformar um layout estático (HTML/CSS) em uma aplicação web dinâmica utilizando **Node.js**, integrando-o com uma API real de notícias.

## 👤 Identificação
**Nome:** Laura Nobre


**Curso:** Desenvolvimento de Sistemas


**Unidade Curricular:** Programação Back-End

## 📝 Descrição do Projeto
O **Portal Notícias Hoje** é uma aplicação web que consome dados em tempo real da [NewsAPI](https://newsapi.org/). O sistema permite:
* Visualizar as principais manchetes do momento na página inicial.
* Realizar buscas por assuntos específicos através de uma barra de pesquisa.
* Renderizar notícias dinamicamente utilizando o motor de visualização **EJS**.
* Tratar erros de API e imagens ausentes de forma graciosa.

## 🛠️ Tecnologias Utilizadas
* **Node.js**: Ambiente de execução Javascript.
* **Express**: Framework para gerenciar o servidor e rotas.
* **EJS (Embedded JavaScript)**: Para renderização dinâmica do HTML.
* **Axios**: Cliente HTTP para consumir a API externa.
* **Dotenv**: Gerenciamento de variáveis de ambiente e segurança.
* **CSS3**: Estilização responsiva (Grid/Flexbox).

## 🚀 Como Rodar o Projeto

Para executar este projeto em sua máquina local, siga os passos abaixo:

### 1. Pré-requisitos
Certifique-se de ter o [Node.js](https://nodejs.org/) instalado em sua máquina.

### 2. Instalação
Clone este repositório ou baixe os arquivos, abra o terminal na pasta do projeto e execute:

```bash
npm install
```
### 3. Configuração da API Key (.env)
1. Crie um arquivo chamado `.env` na raiz do projeto.
2. Obtenha sua chave em newsapi.org.
3. Adicione o seguinte conteúdo ao arquivo env:

API_KEY=Sua_Chave_Da_NewsAPI_Aqui
PORT=3000API_KEY=Sua_Chave_Da_NewsAPI_Aqui

### **4. Executando o Servidor**
No terminal, execute o comando:
```bash
node app.js
```

## 📂 Estrutura do Projeto

```text
portal-backend/
├── public/           # Arquivos estáticos (CSS, Imagens)
│   ├── css/
│   └── img/
├── views/            # Arquivos de visualização (HTML/EJS)
│   └── index.ejs
├── .env              # Variáveis de ambiente (NÃO INCLUÍDO NO REPO)
├── .gitignore        # Arquivos ignorados pelo Git
├── app.js            # Arquivo principal do servidor
└── package.json      # Dependências do projeto
