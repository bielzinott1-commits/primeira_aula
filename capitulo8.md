# CURSO COMPLETO DE PROGRAMAÇÃO

# Do Zero ao Desenvolvedor Full Stack

## Volume 1 – Git e GitHub Profissional

# CAPÍTULO 8

# Comandos Essenciais do Git: Dominando o Controle de Versão na Prática

> **Objetivo do capítulo:** Ao final deste capítulo, você dominará os principais comandos do Git utilizados diariamente por desenvolvedores profissionais, entenderá o funcionamento de cada comando e saberá como controlar completamente o histórico dos seus projetos.

---

# Introdução

Nos capítulos anteriores você aprendeu:

* O que é Git.
* Como instalar.
* Como criar repositórios.
* Como conectar ao GitHub.
* Como configurar autenticação segura.

Agora chegou o momento de aprender a ferramenta de verdade.

Um programador passa grande parte do tempo utilizando comandos Git para:

* salvar alterações;
* analisar problemas;
* voltar versões;
* trabalhar em equipe;
* organizar projetos.

Dominar Git significa ter controle total sobre a evolução do seu código.

---

# A estrutura de trabalho do Git

Antes dos comandos, precisamos entender onde as alterações ficam.

O Git possui três áreas principais:

```text
                 git add
Arquivo criado  ----------->  Staging Area
                                 |
                                 |
                             git commit
                                 |
                                 ↓
                         Repositório Git
                         (Histórico)
```

---

# 1. git init

## O que faz?

Cria um novo repositório Git.

Comando:

```bash
git init
```

Exemplo:

```bash
mkdir meu-projeto

cd meu-projeto

git init
```

Resultado:

```text
Initialized empty Git repository
```

Agora a pasta está sendo controlada pelo Git.

---

# 2. git status

## O comando mais utilizado do Git

Ele mostra a situação atual do projeto.

Comando:

```bash
git status
```

Exemplo:

```text
Untracked files:

index.html
style.css
```

Ele informa:

* arquivos novos;
* arquivos modificados;
* arquivos preparados para commit;
* branch atual.

---

# Por que usar sempre?

Antes de qualquer ação importante:

```bash
git status
```

É como olhar o painel do carro antes de dirigir.

Ele mostra o estado atual do projeto.

---

# 3. git add

## O que faz?

Adiciona arquivos para a Staging Area.

Exemplo:

```bash
git add arquivo.txt
```

Adicionar tudo:

```bash
git add .
```

---

# Exemplo prático

Você criou:

```
index.html
style.css
script.js
```

Executa:

```bash
git add .
```

Agora os três arquivos estão preparados para o próximo commit.

---

# 4. git commit

## O que faz?

Cria uma nova versão do projeto.

Comando:

```bash
git commit -m "Mensagem"
```

Exemplo:

```bash
git commit -m "Adiciona página inicial"
```

---

# Um bom commit responde:

"O que mudou?"

Exemplos:

Bom:

```text
Adiciona sistema de login
```

Bom:

```text
Corrige erro no cadastro
```

Ruim:

```text
mudanças
```

Ruim:

```text
teste
```

---

# 5. git log

## Mostra o histórico de commits

Comando:

```bash
git log
```

Exemplo:

```text
commit 82ab91f

Author: Davi

Mensagem:
Adiciona página inicial
```

---

# Versão resumida:

```bash
git log --oneline
```

Resultado:

```text
82ab91f Adiciona login
73cd221 Cria estrutura inicial
```

Muito utilizado no dia a dia.

---

# 6. git diff

## Mostra diferenças entre versões

Imagine que você alterou um arquivo.

Antes do commit:

```bash
git diff
```

O Git mostra exatamente:

* linhas removidas;
* linhas adicionadas.

Exemplo:

Antes:

```javascript
console.log("Olá");
```

Depois:

```javascript
console.log("Olá Mundo");
```

O Git identifica a mudança.

---

# 7. git show

Mostra detalhes de um commit específico.

Comando:

```bash
git show ID_DO_COMMIT
```

Exemplo:

```bash
git show a82f91
```

Mostra:

* arquivos alterados;
* autor;
* mensagem;
* mudanças realizadas.

---

# 8. git restore

Usado para desfazer alterações.

Exemplo:

Você modificou um arquivo:

```text
app.js
```

Mas quer voltar ao estado anterior:

```bash
git restore app.js
```

A alteração será removida.

---

# Cuidado

Esse comando pode apagar mudanças que ainda não foram salvas em um commit.

Sempre tenha atenção.

---

# 9. git rm

Remove arquivos do Git.

Exemplo:

```bash
git rm arquivo.txt
```

Ele remove:

* do computador;
* do controle do Git.

---

# 10. git mv

Move ou renomeia arquivos.

Exemplo:

```bash
git mv antigo.txt novo.txt
```

O Git registra a mudança corretamente.

---

# 11. git branch

Mostra as branches existentes.

Comando:

```bash
git branch
```

Exemplo:

```text
* main
  desenvolvimento
```

O símbolo:

```text
*
```

indica a branch atual.

---

# Criando uma branch

```bash
git branch nova-funcao
```

Exemplo:

```bash
git branch sistema-login
```

Agora existe uma nova linha de desenvolvimento.

---

# 12. git switch

Troca de branch.

Exemplo:

```bash
git switch sistema-login
```

Agora você está trabalhando nela.

---

# Criar e entrar em uma branch:

```bash
git switch -c nova-funcao
```

Esse comando faz duas coisas:

1. Cria.
2. Entra nela.

---

# 13. git merge

Une duas branches.

Exemplo:

Você criou:

```
main
 |
 |
login
```

Terminou o desenvolvimento.

Volta para main:

```bash
git switch main
```

Depois:

```bash
git merge login
```

Agora a funcionalidade foi incorporada.

---

# 14. git rebase

O rebase reorganiza o histórico.

Exemplo:

Antes:

```
A---B---C main

     D---E funcionalidade
```

Depois:

```
A---B---C---D---E
```

Ele deixa o histórico mais linear.

---

# Diferença:

Merge:

Mantém a história real.

Rebase:

Reescreve a história.

---

# 15. git stash

Guarda alterações temporariamente.

Imagine:

Você está trabalhando em uma função.

De repente precisa trocar de branch.

Mas ainda não quer criar commit.

Use:

```bash
git stash
```

Suas alterações ficam guardadas.

Depois:

```bash
git stash pop
```

Recupera tudo.

---

# 16. git remote

Mostra conexões com repositórios externos.

Comando:

```bash
git remote -v
```

Exemplo:

```text
origin github.com/projeto
```

---

# Adicionar remoto:

```bash
git remote add origin URL
```

---

# 17. git push

Envia commits para o GitHub.

Comando:

```bash
git push
```

Exemplo inicial:

```bash
git push -u origin main
```

---

# 18. git pull

Baixa alterações do GitHub.

Comando:

```bash
git pull
```

Ele faz:

```text
git fetch

+

git merge
```

---

# 19. git fetch

Busca informações do servidor.

Comando:

```bash
git fetch
```

Diferente do pull:

Ele não altera seu código automaticamente.

---

# 20. git clone

Copia um repositório existente.

Exemplo:

```bash
git clone https://github.com/projeto.git
```

Ele baixa:

* arquivos;
* histórico;
* branches.

---

# 21. git tag

Cria versões importantes.

Exemplo:

```bash
git tag v1.0
```

Muito usado em lançamentos.

Exemplo:

```
v1.0
v2.0
v3.0
```

---

# 22. git blame

Mostra quem modificou cada linha.

Comando:

```bash
git blame arquivo.js
```

Exemplo:

```text
João  linha 10
Maria linha 11
Carlos linha 12
```

Útil para encontrar responsáveis por alterações.

---

# 23. git reset

Volta o histórico.

Existem três tipos principais:

## Soft

Mantém alterações.

```bash
git reset --soft
```

---

## Mixed

Remove do commit, mas mantém arquivos.

```bash
git reset
```

---

## Hard

Apaga tudo.

```bash
git reset --hard
```

⚠️ Use com muito cuidado.

---

# 24. git revert

Cria um novo commit desfazendo outro.

Mais seguro para projetos compartilhados.

Exemplo:

```bash
git revert ID_DO_COMMIT
```

---

# Reset x Revert

| Reset            | Revert           |
| ---------------- | ---------------- |
| Remove histórico | Mantém histórico |
| Mais perigoso    | Mais seguro      |
| Uso local        | Uso profissional |

---

# Fluxo profissional diário

Um desenvolvedor normalmente faz:

```bash
git pull

↓

Editar código

↓

git status

↓

git add .

↓

git commit -m "Descrição"

↓

git push
```

Esse ciclo acontece centenas de vezes durante um projeto.

---

# Alias: criando atalhos

Você pode criar comandos personalizados.

Exemplo:

```bash
git config --global alias.s status
```

Agora:

```bash
git s
```

é igual a:

```bash
git status
```

---

# Arquivo .gitignore

Um dos arquivos mais importantes.

Ele informa ao Git quais arquivos NÃO devem ser enviados.

Exemplo:

```text
node_modules/

.env

*.log
```

Muito utilizado em projetos profissionais.

---

# Boas práticas profissionais

✔ Faça commits pequenos.

✔ Use mensagens claras.

✔ Atualize o projeto antes de começar.

✔ Não trabalhe diretamente sempre na main.

✔ Nunca envie senhas.

✔ Use branches.

✔ Revise antes de fazer push.

---

# Resumo do capítulo

Neste capítulo você aprendeu:

* `git init`
* `git status`
* `git add`
* `git commit`
* `git log`
* `git diff`
* `git show`
* `git restore`
* `git rm`
* `git mv`
* `git branch`
* `git switch`
* `git merge`
* `git rebase`
* `git stash`
* `git remote`
* `git push`
* `git pull`
* `git fetch`
* `git clone`
* `git tag`
* `git blame`
* `git reset`
* `git revert`
* `.gitignore`

Agora você conhece praticamente todos os comandos usados no trabalho real com Git.

---

# Exercícios

1. Explique o fluxo entre `git add` e `git commit`.
2. Qual a diferença entre `git pull` e `git fetch`?
3. Para que serve uma branch?
4. Quando usar `git stash`?
5. Qual a diferença entre reset e revert?
6. Para que serve o arquivo `.gitignore`?
7. Crie um projeto, faça 5 commits e visualize usando `git log --oneline`.
8. Crie uma branch, faça alterações e faça um merge.

---

# Projeto Prático Profissional

Crie um projeto chamado:

```
Sistema-Cadastro
```

Faça:

### Branch main

Estrutura inicial.

### Branch desenvolvimento

Adicionar:

* cadastro de usuários;
* tela inicial;
* documentação.

Faça pelo menos:

* 10 commits;
* 2 branches;
* 1 merge;
* 1 README;
* 1 arquivo `.gitignore`.

Depois publique no GitHub.

---

## Próximo capítulo

No **Capítulo 9**, você aprenderá **Markdown e criação de READMEs profissionais**, aprendendo como transformar um simples repositório em uma apresentação de alto nível para empresas, recrutadores e comunidades de programação.
