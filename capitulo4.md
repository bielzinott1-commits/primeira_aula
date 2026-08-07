# CURSO COMPLETO DE PROGRAMAÇÃO

## Do Zero ao Desenvolvedor Full Stack

### **Volume 1 – Fundamentos da Computação e Introdução ao Git**

# CAPÍTULO 4

# Git: O Guia Definitivo para Controle de Versão

> **Objetivo do capítulo:** Ao final deste capítulo você compreenderá profundamente o que é o Git, por que ele foi criado, como funciona internamente, quais problemas ele resolve e por que praticamente todas as empresas de tecnologia do mundo o utilizam.

---

# Introdução

Imagine que você passou **6 meses** desenvolvendo um sistema.

Tudo está funcionando perfeitamente.

Então você decide adicionar uma nova funcionalidade.

Depois de algumas horas programando...

💥 O sistema para de funcionar.

Você tenta desfazer.

Mas já salvou o arquivo.

Agora você não sabe:

* como estava ontem;
* o que alterou;
* qual arquivo causou o problema.

Resultado:

Você perdeu dias de trabalho.

Foi exatamente para resolver esse tipo de problema que nasceu o **Git**.

Hoje ele é considerado uma das ferramentas mais importantes que um programador pode aprender.

---

# O que é Versionamento?

Antes de entender o Git, precisamos entender o conceito de **versionamento**.

Versionar significa **guardar diferentes versões de um projeto ao longo do tempo**.

Imagine um trabalho da escola.

Você salva assim:

```
Trabalho.docx
```

Depois faz alterações.

```
Trabalho Novo.docx
```

Depois:

```
Trabalho Novo Final.docx
```

Depois:

```
Trabalho Final Agora Vai.docx
```

Depois:

```
Trabalho Final Definitivo.docx
```

Depois:

```
Trabalho Final Definitivo 2.docx
```

Depois:

```
Trabalho Final Definitivo 2 Correto.docx
```

Todo mundo já fez isso.

O problema é que isso vira uma bagunça.

O Git resolve exatamente isso.

---

# O que é o Git?

O Git é um **Sistema de Controle de Versão Distribuído**.

Em inglês:

> **Distributed Version Control System (DVCS)**

Ele registra cada alteração feita em um projeto.

Cada modificação fica armazenada como um histórico.

Você pode voltar para qualquer ponto do desenvolvimento.

---

# Quem criou o Git?

O Git foi criado em **2005** por:

## Linus Torvalds

O mesmo criador do sistema operacional **Linux**.

### Por que ele criou?

Na época, milhares de pessoas colaboravam no desenvolvimento do Linux.

O sistema de versionamento utilizado apresentava limitações.

Linus precisava de uma ferramenta que fosse:

* extremamente rápida;
* segura;
* distribuída;
* gratuita;
* confiável.

Como não encontrou uma solução adequada, decidiu criar o Git.

Hoje ele é utilizado por milhões de desenvolvedores em todo o mundo.

---

# Por que o Git é tão importante?

Sem Git:

* não existe histórico organizado;
* trabalhar em equipe é muito difícil;
* recuperar versões antigas é complicado;
* identificar erros leva mais tempo.

Com Git:

✔ Histórico completo.

✔ Recuperação de versões.

✔ Trabalho em equipe.

✔ Segurança.

✔ Organização.

✔ Facilidade para testar novas ideias.

---

# O que significa "Controle de Versão"?

Controle de versão é acompanhar todas as alterações realizadas em um projeto.

Exemplo:

```
Versão 1.0
```

Programa funcionando.

↓

```
Versão 1.1
```

Adicionado sistema de login.

↓

```
Versão 1.2
```

Corrigido erro.

↓

```
Versão 2.0
```

Nova interface.

Cada uma dessas versões fica registrada.

---

# O Git não salva apenas arquivos

Esse é um erro muito comum.

O Git salva:

* alterações;
* histórico;
* autores;
* horários;
* comentários;
* relações entre versões.

Ele sabe exatamente:

Quem alterou.

Quando alterou.

O que foi alterado.

---

# Git x Backup

Muitas pessoas confundem.

## Backup

Serve para recuperar arquivos perdidos.

Exemplo:

Você copia uma pasta para um HD externo.

Isso é backup.

---

## Git

Serve para controlar a evolução do projeto.

Ele registra o histórico completo.

São coisas diferentes.

Uma empresa utiliza ambos.

---

# Git x GitHub

Essa é uma das maiores dúvidas de iniciantes.

## Git

É um programa instalado no computador.

Ele funciona até sem internet.

Tudo acontece localmente.

---

## GitHub

É uma plataforma online.

Ela armazena repositórios Git na nuvem.

Você envia seus projetos para lá.

---

## Comparação

| Git                     | GitHub                               |
| ----------------------- | ------------------------------------ |
| Programa                | Plataforma                           |
| Funciona offline        | Precisa de internet para sincronizar |
| Versiona código         | Hospeda repositórios                 |
| Instalado no computador | Acessado pelo navegador ou Git       |

---

# O que é um Repositório?

Um repositório é o local onde o Git armazena todo o histórico de um projeto.

Imagine uma pasta especial.

Dentro dela ficam:

```
Projeto

├── index.html

├── style.css

├── app.js

└── histórico completo
```

Esse histórico é gerenciado pelo Git.

---

# O diretório oculto `.git`

Quando você inicializa um repositório, o Git cria automaticamente uma pasta oculta chamada:

```
.git
```

Ela contém:

* histórico;
* configurações;
* branches;
* commits;
* referências;
* objetos internos.

**Nunca apague essa pasta**, a menos que queira remover completamente o controle de versão do projeto.

---

# Como o Git funciona internamente?

O Git não salva uma cópia inteira do projeto a cada alteração.

Em vez disso, ele registra apenas as diferenças entre as versões.

Isso torna o sistema:

* mais rápido;
* mais eficiente;
* econômico em armazenamento.

---

# O ciclo básico do Git

Quase todo trabalho com Git segue este fluxo:

```
Criar projeto

↓

Modificar arquivos

↓

Adicionar alterações

↓

Criar um commit

↓

Repetir
```

---

# O que é um Commit?

Um commit é como tirar uma fotografia do estado atual do projeto.

Imagine um álbum de fotos.

Cada foto representa um momento.

Da mesma forma, cada commit representa uma versão do código.

Exemplo:

```
Commit 1

Projeto vazio.
```

↓

```
Commit 2

Página inicial criada.
```

↓

```
Commit 3

Sistema de login.
```

↓

```
Commit 4

Correção de erros.
```

Você pode voltar para qualquer uma dessas versões.

---

# O que é uma Branch?

Imagine uma árvore.

```
Tronco

↓

Galho

↓

Outro galho
```

Uma branch funciona como um galho.

Ela permite criar novas funcionalidades sem modificar a versão principal.

Isso evita riscos.

Se algo der errado, basta descartar a branch.

---

# Branch Principal

Hoje a maioria dos projetos utiliza:

```
main
```

Antigamente era comum utilizar:

```
master
```

A branch principal contém a versão estável do projeto.

---

# O que é um Merge?

Merge significa unir.

Imagine:

```
main

↓

Nova Branch

↓

Adicionar Login

↓

Merge
```

Agora a funcionalidade passa a fazer parte da versão principal.

---

# O que é um Conflito?

Às vezes duas pessoas alteram a mesma linha do mesmo arquivo.

Exemplo:

João modifica:

```
Cor = Azul
```

Maria modifica:

```
Cor = Verde
```

Quando tentam unir os códigos, o Git não sabe qual manter.

Isso gera um conflito.

O desenvolvedor escolhe a versão correta.

---

# O que é um Clone?

Clonar significa copiar um repositório para o computador.

Exemplo:

Projeto disponível no GitHub.

↓

Você faz um clone.

↓

Agora possui uma cópia completa.

---

# O que é um Push?

Push significa enviar alterações locais para um servidor remoto.

Fluxo:

```
Computador

↓

GitHub
```

---

# O que é um Pull?

Pull significa trazer alterações do servidor para o computador.

Fluxo:

```
GitHub

↓

Computador
```

---

# O que é um Fork?

Fork significa criar uma cópia de um projeto em sua própria conta.

Muito utilizado em projetos de código aberto.

Você pode modificar sua cópia sem afetar o projeto original.

---

# O que é um Pull Request (PR)?

Depois de modificar um projeto, você pode solicitar que suas alterações sejam incorporadas ao repositório principal.

Esse pedido é chamado de **Pull Request**.

Antes de aceitar, os responsáveis normalmente revisam o código.

---

# Boas práticas com Git

* Faça commits pequenos e frequentes.
* Escreva mensagens claras.
* Não envie arquivos desnecessários.
* Use branches para novas funcionalidades.
* Teste o código antes de criar um commit.
* Não faça tudo diretamente na branch principal.

---

# Exemplos de boas mensagens de commit

✔ `Adiciona tela de login`

✔ `Corrige validação de senha`

✔ `Atualiza documentação`

✔ `Refatora componente de cadastro`

Evite mensagens como:

❌ `teste`

❌ `alterações`

❌ `aaaa`

❌ `corrigi`

---

# Onde o Git é utilizado?

Praticamente em todas as empresas de tecnologia.

Alguns exemplos incluem organizações que desenvolvem:

* sistemas bancários;
* redes sociais;
* plataformas de streaming;
* aplicativos móveis;
* jogos;
* serviços em nuvem;
* ferramentas de inteligência artificial.

Saber Git é considerado uma habilidade essencial para desenvolvedores.

---

# Curiosidades

* O Git é um projeto de código aberto.
* Milhões de repositórios utilizam Git diariamente.
* Grandes projetos, como o kernel do Linux, são desenvolvidos com Git.
* Você pode utilizar Git totalmente offline e sincronizar depois.

---

# Resumo do capítulo

Você aprendeu:

* O que é versionamento.
* O que é o Git.
* Quem criou o Git.
* Diferença entre Git e GitHub.
* O que é um repositório.
* O papel da pasta `.git`.
* Como o Git armazena o histórico.
* O que são commits, branches, merges e conflitos.
* O que significam clone, push, pull, fork e pull request.
* Boas práticas para trabalhar com Git.

---

# Exercícios

1. Explique com suas palavras o que é controle de versão.
2. Qual a diferença entre Git e GitHub?
3. O que é um repositório?
4. Para que serve a pasta `.git`?
5. O que representa um commit?
6. O que é uma branch e por que ela é útil?
7. Qual a diferença entre `push` e `pull`?
8. O que é um conflito de merge?
9. Quando faz sentido criar um fork de um projeto?
10. Escreva três exemplos de boas mensagens de commit.

---

# Projeto Prático

Imagine que você está desenvolvendo um sistema para uma biblioteca.

Descreva como você organizaria o uso do Git durante o projeto:

* Quais funcionalidades seriam desenvolvidas em branches separadas?
* Em que momentos você faria commits?
* Como nomearia seus commits?
* Quando faria um merge para a branch principal?
* Como evitaria conflitos ao trabalhar com outros desenvolvedores?

Esse exercício ajudará você a pensar como um profissional antes mesmo de começar a usar os comandos do Git.

---

## Próximo capítulo

No **Capítulo 5**, vamos instalar o **Git** no Windows, configurar seu ambiente de desenvolvimento e aprender os **primeiros comandos na prática**, preparando o terreno para criar seu primeiro repositório e iniciar um fluxo de trabalho profissional.
