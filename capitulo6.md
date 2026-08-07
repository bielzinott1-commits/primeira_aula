# CURSO COMPLETO DE PROGRAMAÇÃO

## Do Zero ao Desenvolvedor Full Stack

### **Volume 1 – Git e GitHub Profissional**

# CAPÍTULO 6

# GitHub: Criando Sua Conta, Configurando Seu Perfil e Publicando Seu Primeiro Repositório

> **Objetivo do capítulo:** Ao final deste capítulo, você terá uma conta profissional no GitHub, entenderá como funciona a plataforma, saberá criar repositórios, publicar seus projetos e compreenderá por que o GitHub é uma das ferramentas mais importantes para qualquer desenvolvedor.

---

# Introdução

Você já aprendeu o que é o Git e como utilizá-lo no seu computador.

Agora chegou o momento de conhecer o **GitHub**, a plataforma que revolucionou a forma como desenvolvedores compartilham código e colaboram em projetos.

É comum ouvir frases como:

* "Manda o link do seu GitHub."
* "Você tem portfólio no GitHub?"
* "Qual é o seu repositório?"

Isso acontece porque o GitHub se tornou uma espécie de **currículo técnico** para programadores.

---

# O que é o GitHub?

O GitHub é uma plataforma baseada em Git que permite armazenar repositórios na nuvem.

Imagine que o Git é um caderno onde você escreve a história do seu projeto.

O GitHub é uma biblioteca onde você pode guardar esse caderno, compartilhá-lo com outras pessoas e trabalhar em equipe.

Com ele, você pode:

* Publicar seus projetos.
* Colaborar com outros desenvolvedores.
* Contribuir para projetos de código aberto.
* Criar um portfólio profissional.
* Automatizar tarefas.
* Hospedar sites estáticos.
* Gerenciar equipes e projetos.

---

# Git x GitHub (Revisão)

| Git                              | GitHub                 |
| -------------------------------- | ---------------------- |
| Programa instalado no computador | Plataforma online      |
| Funciona offline                 | Funciona pela internet |
| Versiona arquivos                | Hospeda repositórios   |
| Controla histórico               | Compartilha projetos   |

**Resumo:**

* Git = ferramenta de versionamento.
* GitHub = plataforma que utiliza Git.

---

# Por que empresas pedem GitHub?

Quando uma empresa analisa um candidato, ela pode observar:

* Organização dos projetos.
* Frequência de commits.
* Qualidade do código.
* Documentação.
* Estrutura dos repositórios.
* Participação em projetos colaborativos.

Um GitHub bem organizado pode causar uma excelente primeira impressão.

---

# Criando sua conta

## Passo 1

Acesse o site oficial do GitHub.

[https://github.com](https://github.com)

---

## Passo 2

Clique em:

```text
Sign Up
```

---

## Passo 3

Informe:

* E-mail
* Senha
* Nome de usuário

Escolha um nome de usuário profissional.

Exemplos:

```
joaosilva
```

```
gabrieldev
```

```
lucasoliveira
```

Evite nomes como:

```
narutogamer123
```

```
rei_do_free_fire
```

```
xXDarkPlayerXx
```

Seu nome de usuário fará parte da URL do seu perfil.

Exemplo:

```
https://github.com/seunome
```

---

# Confirmando a conta

Após criar a conta:

* confirme o e-mail;
* faça login;
* personalize seu perfil.

---

# Conhecendo a interface

Ao entrar no GitHub, você verá:

## Home

Mostra atividades recentes.

---

## Repositories

Lista todos os seus projetos.

---

## Projects

Ferramenta para organizar tarefas.

---

## Issues

Gerencia problemas e melhorias.

---

## Pull Requests

Solicitações para adicionar alterações a um projeto.

---

## Profile

Seu perfil público.

---

# Criando seu primeiro repositório

Clique em:

```
New Repository
```

Preencha:

**Nome**

Exemplo:

```
MeuPrimeiroProjeto
```

Descrição:

```
Meu primeiro projeto utilizando Git e GitHub.
```

---

# Público ou Privado?

## Público

Qualquer pessoa pode visualizar o código.

Ideal para:

* portfólio;
* estudos;
* projetos open source.

---

## Privado

Somente pessoas autorizadas podem acessar.

Ideal para:

* projetos pessoais;
* trabalhos internos;
* códigos confidenciais.

---

# Inicializar com README?

Você verá a opção:

```
Add a README file
```

O README é o cartão de visitas do projeto.

Recomenda-se marcar essa opção quando o repositório ainda não existe localmente.

Se você já criou um repositório com Git no computador, normalmente deixará essa opção desmarcada para evitar conflitos iniciais.

---

# O que é README?

README é um arquivo escrito em Markdown.

Ele explica:

* objetivo do projeto;
* tecnologias utilizadas;
* instalação;
* como executar;
* autor;
* licença.

Exemplo:

```markdown
# Sistema Escolar

Projeto desenvolvido durante meus estudos.

## Tecnologias

- HTML
- CSS
- JavaScript

## Autor

João Silva
```

Um bom README aumenta a qualidade do projeto.

---

# Clonando um repositório

Se um projeto já está no GitHub, você pode copiá-lo para o computador.

Clique em:

```
Code
```

Depois copie o endereço.

No terminal:

```bash
git clone URL_DO_REPOSITORIO
```

Exemplo:

```bash
git clone https://github.com/usuario/projeto.git
```

Isso cria uma cópia completa do projeto no seu computador.

---

# Ligando um projeto local ao GitHub

Suponha que você já tenha um projeto com Git no computador.

Primeiro, adicione o repositório remoto:

```bash
git remote add origin URL_DO_REPOSITORIO
```

Exemplo:

```bash
git remote add origin https://github.com/usuario/meuprojeto.git
```

Agora seu projeto local sabe para qual repositório remoto deve enviar as alterações.

---

# Verificando os repositórios remotos

Digite:

```bash
git remote -v
```

Saída:

```
origin https://github.com/usuario/projeto.git
```

---

# Enviando o projeto para o GitHub

Depois de criar commits localmente, envie o histórico:

```bash
git push -u origin main
```

Explicação:

* `push`: envia alterações.
* `origin`: nome padrão do repositório remoto.
* `main`: branch principal.
* `-u`: cria uma associação entre a branch local e a remota.

Nas próximas vezes, bastará usar:

```bash
git push
```

---

# Baixando alterações do GitHub

Para trazer alterações feitas por outras pessoas:

```bash
git pull
```

O Git buscará as mudanças no repositório remoto e tentará integrá-las ao seu projeto.

---

# Atualizando informações do repositório

Antes de enviar ou baixar alterações, o Git pode consultar o servidor remoto:

```bash
git fetch
```

Esse comando baixa informações sobre novas branches e commits, mas não modifica automaticamente seus arquivos.

---

# O fluxo completo

```text
Criar projeto
        ↓
git init
        ↓
git add .
        ↓
git commit
        ↓
Criar repositório no GitHub
        ↓
git remote add origin
        ↓
git push
        ↓
Projeto publicado
```

---

# Organização profissional

Um repositório profissional normalmente possui:

```
Projeto

README.md

LICENSE

.gitignore

src/

docs/

assets/

tests/
```

Essa estrutura facilita a manutenção do projeto.

---

# O que é Open Source?

Open Source significa **código aberto**.

Qualquer pessoa pode:

* estudar;
* contribuir;
* sugerir melhorias;
* corrigir erros (quando permitido pela licença do projeto).

Grandes projetos open source impulsionam a evolução da tecnologia.

---

# O que é um Fork?

Fork cria uma cópia de um repositório na sua conta.

Você pode modificar essa cópia sem afetar o projeto original.

Depois, se desejar, poderá enviar um Pull Request propondo que suas alterações sejam incorporadas.

---

# O que é um Pull Request?

Imagine que você encontrou um erro em um projeto open source.

Você:

1. Faz um fork.
2. Corrige o problema.
3. Envia um Pull Request.

Os responsáveis analisam sua contribuição.

Se ela for aprovada, suas alterações entram no projeto oficial.

---

# Como montar um GitHub profissional

Um bom perfil geralmente possui:

* Foto de perfil.
* Nome real.
* Biografia objetiva.
* Localização (opcional).
* Links para LinkedIn ou portfólio.
* Repositórios organizados.
* README bem escrito.
* Commits frequentes.

Evite repositórios vazios ou sem descrição.

---

# Erros comuns

❌ Criar dezenas de repositórios abandonados.

❌ Não escrever README.

❌ Colocar senhas ou chaves privadas no repositório.

❌ Fazer apenas um commit gigante.

❌ Publicar arquivos desnecessários (como dependências ou arquivos temporários).

---

# Resumo do capítulo

Você aprendeu:

* O que é o GitHub.
* Diferença entre Git e GitHub.
* Como criar uma conta.
* Como criar um repositório.
* O que é um README.
* Como clonar projetos.
* Como conectar um projeto local ao GitHub.
* Como enviar (`git push`) e receber (`git pull`) alterações.
* O que são `git fetch`, Fork e Pull Request.
* Como organizar um perfil profissional.

Agora você já é capaz de publicar seus projetos e começar a construir um portfólio público.

---

# Exercícios

1. Explique a diferença entre Git e GitHub.
2. Quando é melhor criar um repositório público? E um privado?
3. Para que serve o arquivo `README.md`?
4. Qual comando conecta um repositório local ao GitHub?
5. O que faz o comando `git push`?
6. Qual a diferença entre `git pull` e `git fetch`?
7. O que é um Fork?
8. Como funciona um Pull Request?
9. Quais características tornam um perfil do GitHub mais profissional?
10. Pesquise um projeto open source famoso e identifique onde ficam o README, a licença e a pasta principal do código.

---

# Projeto Prático

Crie sua conta no GitHub e publique um projeto simples contendo:

* Um arquivo `README.md` apresentando o projeto.
* Pelo menos três commits com mensagens descritivas.
* Um arquivo `.gitignore` apropriado para a linguagem utilizada.
* Uma licença (como MIT, se fizer sentido para o projeto).

Depois, acesse seu perfil e verifique se o repositório aparece corretamente.

Esse será o primeiro passo para construir um portfólio que poderá ser mostrado a professores, colegas e futuros recrutadores.

---

## Próximo capítulo

No **Capítulo 7**, entraremos em um dos temas mais importantes para quem utiliza GitHub: **autenticação segura**. Você aprenderá o que são **SSH**, **HTTPS**, **chaves pública e privada**, **tokens de acesso (Personal Access Tokens)**, como gerar suas chaves, configurá-las corretamente e proteger seus repositórios, entendendo por que essas práticas são essenciais no ambiente profissional.
