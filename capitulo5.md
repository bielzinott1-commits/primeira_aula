# CURSO COMPLETO DE PROGRAMAÇÃO

# Do Zero ao Desenvolvedor Full Stack

## Volume 1 – Git e GitHub Profissional

# CAPÍTULO 5

# Instalando, Configurando e Utilizando o Git Pela Primeira Vez

> **Objetivo:** Neste capítulo você aprenderá a instalar corretamente o Git, configurar seu ambiente de trabalho, entender o terminal e executar seus primeiros comandos. Ao final, você terá seu computador preparado para começar a versionar projetos como um desenvolvedor profissional.

---

# Introdução

Agora que você já sabe o que é o Git e por que ele é tão importante, chegou o momento de colocar a mão na massa.

Neste capítulo você aprenderá:

* Como instalar o Git.
* Como verificar se ele foi instalado corretamente.
* Como funciona o Terminal (Prompt de Comando, PowerShell e Git Bash).
* Como configurar seu nome e e-mail.
* Como criar seu primeiro repositório.
* Como fazer seu primeiro commit.
* Como visualizar o histórico do projeto.

Ao terminar este capítulo, você já estará utilizando o Git de verdade.

---

# O que é o Terminal?

Antes de usar o Git, você precisa conhecer o **Terminal**.

O Terminal é um programa que permite controlar o computador por meio de comandos digitados.

Você pode imaginar o Terminal como uma conversa direta com o sistema operacional.

Enquanto uma interface gráfica usa botões e janelas, o Terminal utiliza texto.

Exemplo:

```bash
mkdir MeuProjeto
```

Esse comando cria uma nova pasta chamada **MeuProjeto**.

---

# Tipos de Terminal no Windows

Ao instalar o Git, você terá acesso a diferentes formas de executar comandos.

## Prompt de Comando (CMD)

É o terminal tradicional do Windows.

Vantagens:

* Simples.
* Já vem instalado.

Desvantagens:

* Menos recursos para desenvolvimento.

---

## PowerShell

É um terminal mais moderno da Microsoft.

Vantagens:

* Mais poderoso.
* Automatização de tarefas.
* Muito usado por administradores de sistemas.

---

## Git Bash ⭐ (Recomendado)

Quando o Git é instalado, o Git Bash também é instalado.

Ele simula um ambiente Linux no Windows.

Vantagens:

* Compatível com praticamente todos os tutoriais de Git.
* Comandos semelhantes aos usados em Linux e macOS.
* Muito utilizado por desenvolvedores.

Para este curso utilizaremos principalmente o **Git Bash**.

---

# Instalando o Git

## Passo 1

Acesse o site oficial do Git.

**Site oficial:**

* [https://git-scm.com](https://git-scm.com)

*(No capítulo seguinte aprenderemos a integrar esse Git com o GitHub.)*

---

## Passo 2

Clique em:

```text
Download for Windows
```

O download começará automaticamente.

---

## Passo 3

Abra o instalador.

Na maioria das telas, basta clicar em:

```text
Next
```

As configurações padrão atendem a quase todos os usuários.

---

## Passo 4

Conclua a instalação clicando em:

```text
Install
```

Depois:

```text
Finish
```

---

# Como verificar se o Git foi instalado

Abra o Git Bash.

Digite:

```bash
git --version
```

Exemplo de saída:

```text
git version 2.51.0
```

Se aparecer uma versão semelhante, significa que a instalação foi concluída com sucesso.

---

# Configurando seu nome

Agora vamos dizer ao Git quem é você.

Digite:

```bash
git config --global user.name "Seu Nome"
```

Exemplo:

```bash
git config --global user.name "João Silva"
```

Esse nome aparecerá em todos os commits realizados nesse computador.

---

# Configurando seu e-mail

Digite:

```bash
git config --global user.email "email@exemplo.com"
```

Exemplo:

```bash
git config --global user.email "joao@email.com"
```

Esse e-mail deve, de preferência, ser o mesmo utilizado na sua conta do GitHub.

---

# Verificando as configurações

Para conferir tudo o que foi configurado:

```bash
git config --list
```

Saída semelhante:

```text
user.name=João Silva

user.email=joao@email.com
```

---

# O que significa `--global`?

A opção `--global` informa que essa configuração valerá para todos os repositórios criados pelo usuário nesse computador.

Se você quiser configurar um nome ou e-mail diferente apenas para um projeto específico, basta executar os comandos dentro da pasta do projeto **sem** a opção `--global`.

---

# Navegando entre pastas

Antes de criar um projeto, você precisa saber como navegar pelo sistema de arquivos.

## Ver em qual pasta você está

```bash
pwd
```

Saída:

```text
C:/Users/Joao
```

---

## Listar arquivos

```bash
ls
```

Mostra todos os arquivos e pastas do diretório atual.

---

## Entrar em uma pasta

```bash
cd NomeDaPasta
```

Exemplo:

```bash
cd Projetos
```

---

## Voltar uma pasta

```bash
cd ..
```

---

## Voltar para a pasta inicial

```bash
cd ~
```

---

# Criando uma pasta para projetos

Vamos criar um local para organizar nossos códigos.

```bash
mkdir Projetos
```

Agora entre nela:

```bash
cd Projetos
```

---

# Criando seu primeiro projeto

Crie uma pasta:

```bash
mkdir MeuPrimeiroProjeto
```

Entre nela:

```bash
cd MeuPrimeiroProjeto
```

---

# Inicializando um repositório Git

Agora execute:

```bash
git init
```

Saída:

```text
Initialized empty Git repository
```

Parabéns!

Você acabou de criar seu primeiro repositório Git.

---

# O que mudou?

Se observar os arquivos ocultos da pasta, verá um novo diretório:

```text
.git
```

Ele contém todo o banco de dados do Git para esse projeto.

---

# Criando um arquivo

No terminal:

```bash
touch README.md
```

Se o comando `touch` não funcionar no seu ambiente, você também pode criar o arquivo usando o Explorador de Arquivos ou seu editor de código.

---

# Verificando o status do projeto

Digite:

```bash
git status
```

Saída simplificada:

```text
Untracked files:

README.md
```

O Git está informando que encontrou um arquivo que ainda não faz parte do repositório.

---

# O que significa "Untracked"?

"Untracked" significa **não rastreado**.

Ou seja, o Git sabe que o arquivo existe, mas ainda não começou a acompanhá-lo.

---

# Adicionando um arquivo ao Git

Digite:

```bash
git add README.md
```

Ou, para adicionar todos os arquivos:

```bash
git add .
```

Agora o arquivo está preparado para fazer parte do próximo commit.

---

# O que é a Staging Area?

Antes de criar um commit, o Git coloca as alterações em uma área temporária chamada **Staging Area**.

Fluxo simplificado:

```text
Arquivo alterado
       ↓
git add
       ↓
Staging Area
       ↓
git commit
       ↓
Histórico do projeto
```

A Staging Area permite escolher exatamente quais alterações entrarão no próximo commit.

---

# Criando o primeiro commit

Digite:

```bash
git commit -m "Primeiro commit"
```

Explicação:

* `git commit` cria uma nova versão do projeto.
* `-m` permite escrever a mensagem do commit.

---

# Verificando o histórico

Digite:

```bash
git log
```

Exemplo:

```text
commit a3f5d8...

Author: João Silva

Date: ...

Primeiro commit
```

Cada commit possui um identificador único (hash), autor, data e mensagem.

---

# Hash: a identidade de um commit

Todo commit recebe um código único, semelhante a:

```text
4a7d1ed414474e4033ac29ccb8653d9b
```

Esse hash identifica aquela versão de forma exclusiva.

---

# Resumo do fluxo básico

O fluxo mais comum no Git é:

```text
Editar arquivos
      ↓
git status
      ↓
git add .
      ↓
git commit -m "Mensagem"
      ↓
git log
```

Você repetirá esse ciclo durante toda a sua carreira como desenvolvedor.

---

# Boas práticas

* Faça commits pequenos e frequentes.
* Escreva mensagens claras e objetivas.
* Evite deixar muitas alterações acumuladas antes de criar um commit.
* Organize seus projetos em pastas específicas.
* Utilize um editor de código moderno, como o Visual Studio Code.

---

# Erros comuns

❌ Esquecer de usar `git add` antes do commit.

❌ Criar commits com mensagens como:

```text
teste
```

```text
aaa
```

```text
alterações
```

Prefira mensagens descritivas, como:

```text
Adiciona tela inicial
```

```text
Corrige cálculo de desconto
```

```text
Atualiza documentação
```

---

# Resumo do capítulo

Neste capítulo você aprendeu:

* O que é o Terminal.
* Diferenças entre CMD, PowerShell e Git Bash.
* Como instalar o Git.
* Como configurar nome e e-mail.
* Como criar um repositório.
* O que é a pasta `.git`.
* Como criar arquivos.
* Como usar `git status`.
* O que significa "Untracked".
* O que é a Staging Area.
* Como usar `git add`.
* Como criar um commit.
* Como visualizar o histórico com `git log`.

Agora você já domina o ciclo básico do Git local.

---

# Exercícios

1. Explique a diferença entre CMD, PowerShell e Git Bash.
2. Para que serve o comando `git --version`?
3. Qual a função do comando `git config --global user.name`?
4. O que faz o comando `git init`?
5. O que significa um arquivo estar como "Untracked"?
6. Explique o papel da Staging Area.
7. Qual a diferença entre `git add` e `git commit`?
8. O que é um hash de commit?
9. Escreva o fluxo completo desde a criação de um arquivo até seu registro no histórico do Git.
10. Crie um repositório de teste, faça três commits com mensagens descritivas e utilize `git log` para visualizar o histórico.

---

# Projeto Prático

Crie um repositório chamado **atividade-versionamento** contendo um arquivo `anotacoes.txt`. Faça pelo menos cinco commits, cada um registrando um tópico diferente, como:

* Conceitos de versionamento.
* O que é o Git.
* O que é o GitHub.
* Diferença entre Git e GitHub.
* Primeiros comandos do Git.

Ao final, execute `git log` e observe como o histórico foi construído.

---

## Próximo capítulo

No **Capítulo 6**, você aprenderá a criar uma conta no **GitHub**, configurar seu perfil profissional, conectar seu computador ao GitHub e publicar seu primeiro repositório na internet. Esse será o início da construção do seu portfólio como desenvolvedor.
