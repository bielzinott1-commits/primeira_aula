# CURSO COMPLETO DE PROGRAMAÇÃO

# Do Zero ao Desenvolvedor Full Stack

## Volume 1 – Git e GitHub Profissional

# CAPÍTULO 9

# Markdown e README Profissional: Como Transformar Seu GitHub em um Portfólio de Alto Nível

> **Objetivo do capítulo:** Ao final deste capítulo, você aprenderá a criar documentos profissionais utilizando Markdown, desenvolver READMEs completos para seus projetos e entender como apresentar seu trabalho de forma que empresas e outros desenvolvedores consigam avaliar sua qualidade.

---

# Introdução

Muitos programadores cometem um erro:

Eles acham que apenas o código importa.

Mas em um projeto profissional existem três pilares:

```text
Código de qualidade

+

Boa organização

+

Boa documentação
```

Um projeto sem documentação é como uma máquina sem manual.

Mesmo que funcione, outras pessoas terão dificuldade para entender, utilizar e contribuir.

É por isso que o arquivo mais importante de um repositório GitHub geralmente é:

```text
README.md
```

---

# O que é Markdown?

Markdown é uma linguagem de marcação simples usada para criar textos formatados.

Ela permite criar:

* títulos;
* listas;
* tabelas;
* imagens;
* links;
* códigos;
* documentos organizados.

É muito utilizada em:

* GitHub;
* GitLab;
* documentação de softwares;
* fóruns;
* projetos Open Source.

---

# Por que aprender Markdown?

Porque praticamente todo desenvolvedor utiliza.

Com Markdown você consegue criar:

* documentação profissional;
* páginas de projetos;
* relatórios técnicos;
* anotações de estudos;
* portfólios.

---

# O que significa .md?

Arquivos Markdown possuem a extensão:

```text
.md
```

Exemplo:

```text
README.md
```

O GitHub reconhece automaticamente esses arquivos e transforma o texto em uma página visual.

---

# Criando um arquivo Markdown

Crie:

```text
README.md
```

Dentro dele:

```markdown
# Meu Projeto

Este é meu primeiro projeto.
```

Quando abrir no GitHub, aparecerá formatado.

---

# Títulos em Markdown

Usamos o símbolo:

```text
#
```

Quanto mais símbolos, menor o título.

Exemplo:

```markdown
# Título Principal

## Subtítulo

### Seção menor

#### Detalhe
```

Resultado:

# Título Principal

## Subtítulo

### Seção menor

#### Detalhe

---

# Texto em negrito

Código:

```markdown
**texto importante**
```

Resultado:

**texto importante**

---

# Texto em itálico

Código:

```markdown
*texto*
```

Resultado:

*texto*

---

# Texto riscado

Código:

```markdown
~~texto removido~~
```

Resultado:

~~texto removido~~

---

# Listas

## Lista simples

Código:

```markdown
- HTML
- CSS
- JavaScript
- Python
```

Resultado:

* HTML
* CSS
* JavaScript
* Python

---

# Lista numerada

Código:

```markdown
1. Instalar programa
2. Configurar ambiente
3. Executar projeto
```

Resultado:

1. Instalar programa
2. Configurar ambiente
3. Executar projeto

---

# Links

Código:

```markdown
[GitHub](https://github.com)
```

Resultado:

GitHub

---

# Imagens

Código:

```markdown
![Descrição](imagem.png)
```

Muito utilizado para colocar:

* capturas de tela;
* logos;
* demonstrações.

---

# Códigos no Markdown

Existem duas formas.

## Código pequeno

Usando:

```text
`
```

Exemplo:

```markdown
Use o comando `git status`
```

Resultado:

Use o comando `git status`

---

## Bloco de código

Use três crases:

````markdown
```javascript
console.log("Olá");
```
````

Resultado:

```javascript
console.log("Olá");
```

---

# Especificando linguagens

O GitHub consegue destacar sintaxe.

Exemplo:

JavaScript:

````markdown
```javascript
function soma(a,b){
 return a+b;
}
```
````

Python:

````markdown
```python
print("Olá")
```
````

HTML:

````markdown
```html
<h1>Olá</h1>
```
````

---

# Tabelas

Código:

```markdown
| Tecnologia | Uso |
|------------|-----|
| HTML | Estrutura |
| CSS | Estilo |
| JS | Programação |
```

Resultado:

| Tecnologia | Uso         |
| ---------- | ----------- |
| HTML       | Estrutura   |
| CSS        | Estilo      |
| JS         | Programação |

---

# Checklists

Muito usado em projetos.

Código:

```markdown
- [x] Criar estrutura
- [x] Fazer layout
- [ ] Criar banco de dados
```

Resultado:

* ☑ Criar estrutura
* ☑ Fazer layout
* ☐ Criar banco de dados

---

# Emojis no GitHub

O GitHub aceita emojis.

Exemplo:

```markdown
🚀 Projeto iniciado

🔥 Nova atualização

✅ Finalizado
```

Resultado:

🚀 Projeto iniciado

🔥 Nova atualização

✅ Finalizado

---

# O que é um README?

README significa:

**Read Me**

Ou seja:

"Leia-me".

Ele é o primeiro arquivo que uma pessoa vê ao entrar no projeto.

---

# O objetivo de um README

Um bom README responde:

* O que é esse projeto?
* Para que ele serve?
* Como instalar?
* Como executar?
* Quais tecnologias foram usadas?
* Quem criou?
* Como contribuir?

---

# Estrutura de um README profissional

Um modelo:

```markdown
# Nome do Projeto

Descrição do projeto.

## Sobre

Explicação detalhada.

## Tecnologias

- React
- Node.js
- MongoDB

## Instalação

Passos para instalar.

## Como executar

Comandos necessários.

## Funcionalidades

- Cadastro
- Login
- Dashboard

## Autor

Seu nome.

## Licença

MIT
```

---

# README para portfólio

Se você está buscando emprego ou estágio, seu README deve mostrar:

* organização;
* conhecimento técnico;
* capacidade de comunicação.

---

# Exemplo profissional

```markdown
# Sistema de Gerenciamento Escolar

Aplicação web desenvolvida para controlar alunos, professores e notas.

## Tecnologias

Frontend:
- React
- TypeScript

Backend:
- Node.js

Banco:
- PostgreSQL

## Funcionalidades

✅ Cadastro de usuários

✅ Login

✅ Controle de permissões

✅ Relatórios

## Como executar

Clone o projeto:

git clone URL

Instale dependências:

npm install

Execute:

npm start
```

---

# README do seu perfil do GitHub

Além dos projetos, o próprio perfil pode ter um README.

Para criar:

Crie um repositório com o mesmo nome do seu usuário.

Exemplo:

Usuário:

```text
davigabriel
```

Repositório:

```text
davigabriel
```

O GitHub exibirá automaticamente esse README no seu perfil.

---

# O que colocar no README do perfil?

Exemplo:

```markdown
# Olá, eu sou Davi 👋

Desenvolvedor em formação.

## Atualmente estudando

- JavaScript
- TypeScript
- Git
- GitHub
- Desenvolvimento Web

## Tecnologias

HTML | CSS | JS | Python

## Objetivos

Criar soluções utilizando tecnologia.
```

---

# Badges

Badges são pequenos indicadores visuais.

Exemplo:

```markdown
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E)
```

Eles mostram:

* tecnologias;
* status;
* ferramentas.

Muito utilizados em projetos profissionais.

---

# Capturas de tela

Um projeto visualmente interessante deve mostrar:

* interface;
* funcionamento;
* resultados.

Exemplo:

```markdown
## Demonstração

![Tela inicial](imagem.png)
```

---

# Documentação de instalação

Um bom projeto explica:

## Requisitos

Exemplo:

```markdown
Necessário:

- Node.js 20+
- Git
- Banco PostgreSQL
```

---

# Documentação de comandos

Exemplo:

```markdown
Instalar dependências:

npm install

Executar:

npm run dev
```

---

# Licença

A licença define como outras pessoas podem usar seu código.

Exemplos:

## MIT

Permite praticamente qualquer uso.

Muito comum em projetos Open Source.

---

## GPL

Exige que derivados mantenham a mesma licença.

---

## Apache

Permite uso comercial com algumas proteções.

---

# Erros comuns em READMEs

❌ README vazio.

❌ Apenas escrever:

"Meu projeto".

❌ Não explicar instalação.

❌ Não informar tecnologias.

❌ Usar imagens quebradas.

❌ Ter erros de português.

---

# Como um recrutador olha um GitHub

Normalmente ele observa:

1. Organização dos projetos.

2. Qualidade dos READMEs.

3. Frequência de commits.

4. Tecnologias utilizadas.

5. Capacidade de explicar soluções.

Um README bem feito pode destacar um projeto simples.

---

# Exercício prático

Crie um arquivo:

```text
README.md
```

Faça uma apresentação contendo:

* Seu nome.
* Sua área de interesse.
* Linguagens que está estudando.
* Projetos realizados.
* Objetivos profissionais.

---

# Projeto do capítulo

Crie um repositório chamado:

```text
meu-portfolio
```

Dentro dele:

```
meu-portfolio

├── README.md

├── projetos/

├── imagens/

└── estudos/
```

O README deve conter:

✅ Apresentação pessoal.

✅ Tecnologias.

✅ Projetos.

✅ Objetivos.

✅ Links importantes.

Depois publique no GitHub.

---

# Resumo do capítulo

Neste capítulo você aprendeu:

* O que é Markdown.
* Como criar textos formatados.
* Como usar títulos, listas e tabelas.
* Como inserir códigos.
* Como criar README profissionais.
* Como documentar projetos.
* Como criar um perfil GitHub profissional.
* Como apresentar seus conhecimentos para empresas.

---

# Próximo capítulo

No **Capítulo 10**, você aprenderá sobre **organização profissional de projetos, estrutura de pastas, padrões de código, Clean Code, boas práticas de desenvolvimento e como transformar um projeto simples em um software com qualidade profissional.**
