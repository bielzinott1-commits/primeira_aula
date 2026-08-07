# CURSO COMPLETO DE PROGRAMAÇÃO

## Do Zero ao Desenvolvedor Full Stack

### Volume 1 – Fundamentos da Computação e Introdução ao Git

---

# CAPÍTULO 2

# Como um Computador Funciona e Como Ele Executa um Programa

> **Objetivo do capítulo:** Ao final deste capítulo, você entenderá como um computador funciona internamente, como um programa é executado e por que conhecer esses conceitos fará de você um programador melhor.

---

# Introdução

Muitas pessoas começam a programar sem saber o que acontece "por trás das cortinas". Elas aprendem comandos como `if`, `for`, `while` e `print()`, mas não entendem como essas instruções realmente são executadas.

Um bom desenvolvedor não precisa ser um engenheiro de hardware, mas entender os fundamentos do funcionamento de um computador ajuda a escrever códigos mais rápidos, eficientes e fáceis de manter.

Neste capítulo, você fará uma viagem desde o momento em que aperta o botão de ligar o computador até a execução do seu primeiro programa.

---

# O que é um computador?

Um computador é uma máquina eletrônica criada para **receber dados, processá-los e gerar resultados**.

Ele realiza milhões — ou até bilhões — de operações por segundo, mas sempre seguindo instruções muito específicas.

Todo computador executa quatro etapas básicas:

```
Entrada (Input)
        ↓
Processamento
        ↓
Armazenamento
        ↓
Saída (Output)
```

### Exemplo

Imagine uma calculadora.

**Entrada:** você digita `25 + 10`.

**Processamento:** o processador calcula a soma.

**Armazenamento:** o resultado fica temporariamente na memória.

**Saída:** a tela mostra `35`.

---

# Os principais componentes de um computador

## Processador (CPU)

A CPU (*Central Processing Unit*) é conhecida como o **cérebro do computador**.

Ela executa todas as instruções dos programas.

Quando você escreve:

```python
print("Olá Mundo")
```

Quem realmente executa essa instrução é a CPU.

### O que a CPU faz?

Ela trabalha repetindo um ciclo extremamente rápido:

1. Buscar a instrução na memória.
2. Interpretar a instrução.
3. Executar a instrução.
4. Buscar a próxima.

Esse processo acontece bilhões de vezes por segundo.

---

# Núcleos (Cores)

Antigamente, os processadores possuíam apenas um núcleo.

Hoje existem CPUs com:

* 2 núcleos
* 4 núcleos
* 6 núcleos
* 8 núcleos
* 12 núcleos
* 16 núcleos
* 24 núcleos e mais

Cada núcleo pode executar tarefas simultaneamente, melhorando o desempenho em atividades paralelas.

---

# Frequência (GHz)

Você provavelmente já viu especificações como:

```
3.5 GHz

4.2 GHz

5.0 GHz
```

Isso indica quantos ciclos de processamento a CPU pode realizar por segundo.

Quanto maior a frequência (e mais moderna a arquitetura), maior tende a ser o desempenho, embora outros fatores também influenciem.

---

# Memória RAM

A RAM (*Random Access Memory*) é a memória temporária do computador.

Ela armazena os programas e dados que estão sendo utilizados naquele momento.

Imagine a RAM como uma mesa de trabalho.

Quanto maior a mesa, mais materiais você consegue deixar organizados e acessíveis sem precisar guardá-los.

### Exemplo

Você abre:

* navegador
* Visual Studio Code
* Discord
* Spotify
* Photoshop

Todos esses programas ocupam espaço na memória RAM enquanto estão em execução.

---

# O que acontece quando falta RAM?

Quando a memória RAM fica cheia, o sistema operacional começa a usar parte do armazenamento (SSD ou HD) como memória virtual.

Como SSDs e HDs são muito mais lentos que a RAM, o computador pode apresentar travamentos e lentidão.

---

# Armazenamento: HD e SSD

O armazenamento guarda os dados permanentemente, mesmo com o computador desligado.

### HD (Hard Disk)

Funciona com discos magnéticos giratórios.

Vantagens:

* grande capacidade
* custo menor

Desvantagens:

* mais lento
* sensível a impactos
* maior consumo de energia

### SSD (Solid State Drive)

Utiliza memória eletrônica, sem partes móveis.

Vantagens:

* muito mais rápido
* silencioso
* menor consumo
* maior resistência a impactos

Hoje, o SSD é a opção recomendada para praticamente todos os computadores.

---

# Placa-mãe

A placa-mãe conecta todos os componentes do computador.

Ela permite a comunicação entre:

* CPU
* memória RAM
* SSD
* HD
* placa de vídeo
* portas USB
* rede
* periféricos

Sem ela, os componentes não conseguem trabalhar em conjunto.

---

# Placa de vídeo (GPU)

A GPU (*Graphics Processing Unit*) é responsável por processar gráficos.

Ela é muito usada em:

* jogos
* edição de vídeo
* modelagem 3D
* inteligência artificial
* renderização

Hoje, GPUs também aceleram tarefas de computação paralela, como treinamento de modelos de IA.

---

# Fonte de alimentação

A fonte converte a energia da tomada para as tensões utilizadas pelos componentes do computador.

Uma fonte de boa qualidade aumenta a estabilidade e a segurança do sistema.

---

# Como um programa é executado?

Vamos acompanhar o caminho de um programa simples.

Você escreve:

```python
print("Olá")
```

O fluxo simplificado é:

```
Você escreve o código
        ↓
O interpretador Python lê o arquivo
        ↓
Traduz para instruções compreensíveis pela máquina
        ↓
A CPU executa as instruções
        ↓
A tela exibe "Olá"
```

---

# Compilador e Interpretador

## Compilador

Traduz todo o programa antes da execução.

Exemplos:

* C
* C++
* Rust

Fluxo:

```
Código-fonte
      ↓
Compilador
      ↓
Programa executável
      ↓
Execução
```

### Vantagens

* maior desempenho
* otimizações
* executáveis independentes

### Desvantagens

* é necessário compilar antes de executar

---

## Interpretador

Executa o código diretamente, linha por linha.

Exemplos:

* Python
* JavaScript
* Ruby

Fluxo:

```
Código
     ↓
Interpretador
     ↓
Execução imediata
```

### Vantagens

* desenvolvimento rápido
* testes imediatos

### Desvantagens

* geralmente mais lento que código compilado

---

# O Sistema Operacional

O sistema operacional é o software que gerencia o computador.

Exemplos:

* Windows
* Linux
* macOS

Ele controla:

* memória
* processador
* arquivos
* dispositivos
* segurança
* programas

Sem um sistema operacional, seria extremamente difícil utilizar um computador moderno.

---

# O que acontece quando você abre um programa?

Imagine abrir o Visual Studio Code.

O processo é aproximadamente este:

```
Clique no ícone
        ↓
Sistema Operacional localiza o programa
        ↓
Carrega arquivos para a RAM
        ↓
CPU começa a executar as instruções
        ↓
Janela aparece na tela
```

---

# Como um arquivo é armazenado?

Tudo no computador é representado por bits.

```
0
1
```

Oito bits formam um byte.

```
8 bits = 1 byte
```

Unidades de armazenamento:

| Unidade       | Equivalência |
| ------------- | -----------: |
| Byte (B)      |       8 bits |
| Kilobyte (KB) |   1024 bytes |
| Megabyte (MB) |      1024 KB |
| Gigabyte (GB) |      1024 MB |
| Terabyte (TB) |      1024 GB |

---

# O que é um processo?

Quando um programa está sendo executado, ele se torna um **processo**.

Exemplos:

* Google Chrome
* Discord
* Spotify
* Visual Studio Code

Todos são processos enquanto estão abertos.

---

# O que é uma thread?

Uma thread é uma linha de execução dentro de um processo.

Alguns programas utilizam várias threads para realizar diferentes tarefas ao mesmo tempo, como baixar arquivos, atualizar a interface e reproduzir áudio simultaneamente.

---

# Como tudo isso se conecta?

Quando você programa, acontece aproximadamente isto:

```
Você escreve o código
        ↓
Editor de código
        ↓
Compilador ou Interpretador
        ↓
Sistema Operacional
        ↓
CPU
        ↓
Memória RAM
        ↓
Resultado na tela
```

---

# Curiosidades

* Um computador moderno realiza bilhões de operações por segundo.
* Os processadores atuais possuem bilhões de transistores.
* O sistema operacional gerencia milhares de processos simultaneamente.
* Um navegador moderno pode criar dezenas de processos para uma única janela.

---

# Resumo do capítulo

Neste capítulo você aprendeu:

* O que é um computador.
* Como funciona a CPU.
* O papel da memória RAM.
* Diferença entre HD e SSD.
* O que faz a placa-mãe.
* Para que serve a GPU.
* Como um programa é executado.
* Diferença entre compilador e interpretador.
* O papel do sistema operacional.
* O que são processos e threads.

Esses conceitos são a base para compreender como seus programas interagem com o computador e por que determinadas escolhas de código impactam o desempenho.

---

# Exercícios

1. Explique com suas palavras o papel da CPU.
2. Qual a diferença entre memória RAM e armazenamento?
3. O que acontece quando a memória RAM fica cheia?
4. Cite duas vantagens do SSD em relação ao HD.
5. Qual é a principal diferença entre um compilador e um interpretador?
6. O que é um processo? E uma thread?
7. Descreva, em ordem, o caminho percorrido por um programa desde o código-fonte até sua execução.

---

# Projeto Prático

Pesquise as especificações do seu próprio computador e monte uma ficha técnica contendo:

* Processador (modelo e número de núcleos)
* Quantidade de memória RAM
* Tipo e capacidade do armazenamento (HD ou SSD)
* Placa de vídeo (integrada ou dedicada)
* Sistema operacional
* Versão do sistema

Depois, responda: **como essas características podem influenciar o desempenho de programas, jogos e ferramentas de desenvolvimento?**

---

### Próximo capítulo

No **Capítulo 3**, entraremos no universo das **linguagens de programação**: como elas surgiram, quais são os principais paradigmas, como escolher a linguagem ideal para cada área e por que aprender várias linguagens torna você um desenvolvedor mais completo.
