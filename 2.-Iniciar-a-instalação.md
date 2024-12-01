# Configuração do Ambiente

## Introdução

Esta seção descreve como configurar e rodar o ambiente local do frontend do Zlobackend. Antes de iniciar, certifique-se de que os serviços de backend necessários estão configurados e funcionando corretamente:

- **Front-end**: [Configuração do Ambiente](https://github.com/WesleySardi/projeto-conclusao-curso-frontend)
- **Backend**: [Configuração do Ambiente](https://github.com/WesleySardi/projeto-conclusao-curso-backend)

---

## Pré-requisitos

Antes de configurar o ambiente local, certifique-se de que as seguintes ferramentas estão instaladas em sua máquina:

- **Node.js** (versão 16 ou superior): [Instale aqui](https://nodejs.org/)
- **NPM** (gerenciador de pacotes do Node.js) ou **Yarn**: Instalado juntamente com o Node.js.

Certifique-se também de que as URLs dos serviços de backend estão acessíveis no ambiente local.

---

## Passos para Configuração

### 1. Clonar o Repositório

Abra o terminal e execute o comando abaixo para clonar o repositório do frontend:

```bash
git clone https://github.com/WesleySardi/projeto-conclusao-curso-frontend.git
cd projeto-conclusao-curso-frontend
```

---

### 2. Instalar Dependências

No diretório do projeto, instale todas as dependências necessárias utilizando o gerenciador de pacotes:

```bash
npm install
```

---

### 3. Rodar o Servidor de Desenvolvimento

Execute o seguinte comando para iniciar o servidor de desenvolvimento:

```bash
npm start
```

O aplicativo estará disponível no navegador em [http://localhost:3000](http://localhost:3000).

---

### 4. Build para Produção

Se desejar criar uma versão otimizada para produção, utilize o comando abaixo:

```bash
npm run build
```

A aplicação otimizada será gerada no diretório `build/`. Esse diretório pode ser utilizado para deploy em serviços como AWS, Netlify ou Vercel.

---

## Testes

Para garantir a qualidade do código e evitar regressões, o projeto inclui testes unitários básicos. Utilize o seguinte comando para executar os testes:

```bash
npm test
```

Certifique-se de que todos os testes passam antes de realizar qualquer alteração ou deploy.

---

## Resolução de Problemas

### 1. Problemas com CORS

Se encontrar erros relacionados a CORS ao consumir APIs, verifique as configurações do backend para garantir que a origem do frontend está permitida.

---

### 2. Porta em Uso

Se a porta 3000 já estiver em uso, você pode especificar uma porta diferente ao iniciar o servidor de desenvolvimento:

```bash
PORT=3001 npm start
```

---

### 3. Problemas com Dependências

Se ocorrerem erros relacionados a dependências ao rodar `npm install`, tente limpar o cache do NPM e reinstalar:

```bash
npm cache clean --force
npm install
```

---

## Conclusão

Após seguir os passos acima, o frontend do Zlo Shop estará configurado e pronto para ser utilizado. Certifique-se de que os serviços de backend estão rodando corretamente para garantir uma experiência completa.