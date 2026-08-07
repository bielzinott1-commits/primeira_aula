# CURSO COMPLETO DE PROGRAMAÇÃO

# Do Zero ao Desenvolvedor Full Stack

## Volume 1 – Git, GitHub e Engenharia de Software

# CAPÍTULO 10

# Organização Profissional de Projetos, Estrutura de Pastas e Clean Code

> **Objetivo do capítulo:** Ao final deste capítulo, você entenderá como profissionais organizam projetos reais, aprenderá padrões de estrutura de arquivos, conhecerá princípios de código limpo (Clean Code) e saberá como criar softwares mais fáceis de entender, manter e evoluir.

---

# Introdução

Muitos iniciantes acreditam que programar é apenas fazer o código funcionar.

Mas no mercado profissional existe uma grande diferença entre:

**Código que funciona**

e

**Código profissional.**

Um código profissional precisa ser:

* fácil de entender;
* organizado;
* seguro;
* fácil de modificar;
* preparado para crescer.

Imagine dois projetos:

---

## Projeto A

```text
Projeto

arquivo1.js

teste2.js

novo_final.js

codigo_velho.js
```

Funciona.

Mas ninguém sabe onde está nada.

---

## Projeto B

```text
Projeto

src/

components/

services/

database/

tests/

docs/

README.md
```

Qual parece mais profissional?

O segundo.

Organização é uma habilidade essencial para qualquer desenvolvedor.

---

# O ciclo de vida de um software

Todo software passa por etapas:

```text
Planejamento

↓

Desenvolvimento

↓

Testes

↓

Publicação

↓

Manutenção

↓

Atualizações
```

Um projeto bem organizado facilita todas essas fases.

---

# O que é arquitetura de software?

Arquitetura de software é a forma como as partes de um sistema são organizadas.

É como a planta de uma casa.

Antes de construir:

* define quartos;
* define corredores;
* define estrutura.

No software:

* define módulos;
* define responsabilidades;
* define comunicação.

---

# Por que organizar projetos?

Uma boa organização permite:

## 1. Encontrar arquivos rapidamente

Você sabe onde procurar.

---

## 2. Trabalhar em equipe

Outros desenvolvedores entendem o projeto.

---

## 3. Corrigir problemas

Erros ficam mais fáceis de localizar.

---

## 4. Evoluir o sistema

Adicionar funcionalidades não vira uma bagunça.

---

# Estrutura básica de um projeto

Uma estrutura simples:

```text
MeuProjeto

├── README.md

├── src/

├── assets/

├── tests/

├── docs/

├── package.json

└── .gitignore
```

Vamos entender cada parte.

---

# README.md

Arquivo de apresentação do projeto.

Contém:

* descrição;
* instalação;
* tecnologias;
* funcionamento.

---

# src/

Significa:

**Source**

Código-fonte principal.

Normalmente contém:

```text
src/

├── index.js

├── app.js

└── components/
```

---

# assets/

Arquivos visuais.

Exemplo:

```text
assets/

├── imagens/

├── ícones/

└── fontes/
```

---

# tests/

Local dos testes automatizados.

Exemplo:

```text
tests/

├── login.test.js

└── usuario.test.js
```

---

# docs/

Documentação técnica.

Exemplo:

```text
docs/

├── arquitetura.md

├── requisitos.md
```

---

# .gitignore

Arquivo que informa ao Git o que ignorar.

Exemplo:

```text
node_modules/

.env

dist/

*.log
```

---

# Estrutura Front-end profissional

Um projeto React, por exemplo:

```text
src/

├── components/

├── pages/

├── hooks/

├── services/

├── utils/

├── styles/

├── assets/

└── App.jsx
```

---

# Components

Componentes reutilizáveis.

Exemplo:

```text
components/

├── Button.jsx

├── Header.jsx

└── Card.jsx
```

---

# Pages

Páginas completas.

Exemplo:

```text
pages/

├── Home.jsx

├── Login.jsx

└── Dashboard.jsx
```

---

# Services

Comunicação com APIs.

Exemplo:

```text
services/

api.js

usuarioService.js
```

---

# Utils

Funções auxiliares.

Exemplo:

```text
utils/

formatarData.js

validarEmail.js
```

---

# Estrutura Back-end profissional

Exemplo:

```text
backend/

├── controllers/

├── models/

├── routes/

├── services/

├── database/

├── middlewares/

└── server.js
```

---

# Controllers

Responsáveis por receber requisições.

Exemplo:

Usuário solicita:

"Buscar perfil"

Controller responde.

---

# Models

Representam dados.

Exemplo:

Usuário:

```text
Nome

Email

Senha
```

---

# Routes

Definem caminhos da API.

Exemplo:

```text
GET /usuarios

POST /login
```

---

# Services

Onde fica a lógica principal.

Exemplo:

* enviar e-mail;
* calcular valores;
* processar pagamentos.

---

# Database

Configuração do banco.

Exemplo:

* conexão;
* migrations;
* scripts.

---

# O que é Clean Code?

Clean Code significa:

**Código Limpo.**

É escrever código que outro programador consegue entender.

O conceito ficou famoso pelo livro:

**Clean Code — Robert C. Martin**

---

# Regra principal do Clean Code

> Código deve ser escrito para humanos entenderem, não apenas para computadores executarem.

---

# Exemplo de código ruim

```javascript
let x = 10;

let y = 20;

let z = x+y;

console.log(z);
```

Funciona.

Mas o que significa?

---

# Código melhor

```javascript
const primeiroNumero = 10;

const segundoNumero = 20;

const resultado = primeiroNumero + segundoNumero;

console.log(resultado);
```

Agora qualquer pessoa entende.

---

# Nomes importantes

Evite:

```javascript
let a;

let x;

function calc(){

}
```

Prefira:

```javascript
let quantidadeProdutos;

function calcularTotal(){

}
```

---

# Funções pequenas

Uma função deve fazer uma coisa bem feita.

Ruim:

```javascript
function usuario(){

// cadastra

// envia email

// salva banco

// cria relatório

}
```

Melhor:

```javascript
cadastrarUsuario();

enviarEmail();

gerarRelatorio();
```

---

# Comentários

Comentários não devem explicar código ruim.

Exemplo ruim:

```javascript
// soma dois números
resultado = a+b;
```

Isso é óbvio.

Melhor:

```javascript
// Aplica desconto especial para clientes premium
```

Comentários devem explicar decisões.

---

# Evite repetição

Princípio:

**DRY**

significa:

**Don't Repeat Yourself**

(Não se repita)

---

Ruim:

```javascript
console.log("Olá João");

console.log("Olá Maria");

console.log("Olá Pedro");
```

Melhor:

```javascript
function saudar(nome){

console.log("Olá "+nome);

}
```

---

# Princípio KISS

Significa:

**Keep It Simple, Stupid**

(Mantenha simples)

Não complique soluções simples.

---

# Princípio YAGNI

Significa:

**You Aren't Gonna Need It**

(Você não vai precisar disso)

Não crie funcionalidades antes da hora.

---

# SOLID

São cinco princípios importantes da programação orientada a objetos.

---

# S — Single Responsibility

Uma classe deve ter uma responsabilidade.

Exemplo:

Classe usuário:

* controlar usuário.

Não:

* enviar email;
* gerar PDF;
* conectar banco.

---

# O — Open/Closed

Software deve ser aberto para extensão e fechado para alteração.

Ou seja:

Adicionar funcionalidades sem quebrar código existente.

---

# L — Liskov Substitution

Objetos derivados devem substituir objetos principais sem causar problemas.

---

# I — Interface Segregation

Não obrigue uma classe a implementar coisas que não utiliza.

---

# D — Dependency Inversion

Módulos devem depender de abstrações, não detalhes.

---

# Versionamento profissional

Empresas utilizam padrões.

Um exemplo:

```text
v1.0.0
```

Significa:

```text
1 = versão principal

0 = novas funcionalidades

0 = correções
```

---

# Commits profissionais

Exemplos:

```text
feat: adiciona login
```

```text
fix: corrige erro no cadastro
```

```text
docs: atualiza README
```

```text
style: ajusta interface
```

---

# Organização de branches

Um modelo comum:

```text
main

↓

develop

↓

feature/login

↓

feature/dashboard
```

---

# Ambientes de software

Empresas geralmente possuem:

## Desenvolvimento

Onde programadores trabalham.

---

## Teste

Onde verificam funcionalidades.

---

## Produção

Onde usuários utilizam.

---

# Documentação profissional

Um projeto completo pode possuir:

```text
docs/

├── requisitos.md

├── arquitetura.md

├── instalação.md

└── manual_usuario.md
```

---

# Checklist de um projeto profissional

Antes de publicar:

✅ README criado

✅ Código organizado

✅ `.gitignore` configurado

✅ Commits claros

✅ Sem senhas no código

✅ Documentação criada

✅ Testes realizados

✅ Projeto funcionando

---

# Exercícios

1. Por que organização é importante em projetos?
2. Qual a função da pasta `src`?
3. Para que serve o `.gitignore`?
4. Explique o conceito de Clean Code.
5. O que significa DRY?
6. Qual a importância de nomes claros em variáveis?
7. Explique o princípio KISS.
8. O que são os princípios SOLID?
9. Por que empresas utilizam diferentes ambientes (desenvolvimento, teste e produção)?
10. Como você organizaria um projeto de aplicativo?

---

# Projeto Prático

Crie a estrutura de um projeto chamado:

```text
Sistema-Estudos
```

Organize:

```text
Sistema-Estudos

├── README.md

├── src/

├── docs/

├── tests/

├── assets/

└── .gitignore
```

Depois:

1. Inicialize o Git.
2. Faça commits separados.
3. Publique no GitHub.
4. Escreva um README explicando o projeto.

---

# Resumo do capítulo

Neste capítulo você aprendeu:

* Organização profissional de projetos.
* Estruturas Front-end e Back-end.
* Arquitetura de software.
* Clean Code.
* Boas práticas.
* DRY.
* KISS.
* YAGNI.
* SOLID.
* Versionamento profissional.
* Organização de branches.

Agora você não apenas sabe criar código, mas entende como criar **software organizado e preparado para o mercado profissional**.

---

## Próximo capítulo

No **Capítulo 11**, vamos estudar **Algoritmos e Lógica de Programação**, a base de todo desenvolvedor. Você aprenderá como pensar como um programador, criar soluções, trabalhar com variáveis, condições, loops, funções, estruturas de dados e resolver problemas reais através do código.

para acessar o capitulo 11 do volume 2 acesse este link "[volume 2](https://github.com/bielzinott1-commits/M-DULO-2-Fundamentos-da-Programa-o)"

