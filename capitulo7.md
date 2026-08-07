# CURSO COMPLETO DE PROGRAMAÇÃO

# Do Zero ao Desenvolvedor Full Stack

## Volume 1 – Git e GitHub Profissional

# CAPÍTULO 7

# SSH, Chaves de Acesso e Segurança no GitHub – O Guia Definitivo

> **Objetivo:** Ao final deste capítulo, você entenderá como funciona a autenticação no GitHub, aprenderá a gerar e configurar chaves SSH, conhecerá os Personal Access Tokens (PAT), compreenderá a diferença entre HTTPS e SSH e aprenderá boas práticas de segurança utilizadas por desenvolvedores profissionais.

---

# Introdução

Até agora, você aprendeu a:

* Instalar o Git.
* Criar repositórios.
* Fazer commits.
* Publicar projetos no GitHub.

Mas existe uma pergunta importante:

> **Como o GitHub sabe que é realmente você quem está enviando alterações para um repositório?**

A resposta está na **autenticação**.

Se qualquer pessoa pudesse enviar código para sua conta, seus projetos estariam em risco.

Por isso, o GitHub utiliza mecanismos seguros para verificar sua identidade.

Neste capítulo, você aprenderá como esses mecanismos funcionam.

---

# O que é autenticação?

Autenticação é o processo de provar sua identidade.

Pense em um banco.

Você não entra apenas dizendo:

> "Sou João."

Você precisa provar isso.

Pode ser usando:

* senha;
* cartão;
* biometria;
* reconhecimento facial.

No GitHub acontece a mesma coisa.

---

# Como o GitHub verifica sua identidade?

Existem duas formas principais:

## HTTPS

Você informa suas credenciais (hoje normalmente um **Personal Access Token** em vez da senha).

---

## SSH

Você utiliza um par de chaves criptográficas.

Esta é a forma preferida pela maioria dos desenvolvedores.

---

# O que é criptografia?

Criptografia é uma técnica utilizada para proteger informações.

Imagine uma carta.

Sem criptografia:

```
Olá João.
```

Qualquer pessoa pode ler.

Com criptografia:

```
A9F82D91C9E...
```

Somente quem possui a chave correta consegue interpretar o conteúdo.

---

# O que é SSH?

SSH significa:

**Secure Shell**

É um protocolo que cria uma conexão segura entre seu computador e outro computador (como o GitHub).

Com SSH você consegue:

* enviar código;
* baixar projetos;
* acessar servidores;
* administrar máquinas remotamente.

Tudo de forma criptografada.

---

# Como funciona o SSH?

O SSH utiliza duas chaves.

## Chave Pública

Pode ser compartilhada.

Não há problema se outras pessoas a conhecerem.

Exemplo:

```
ssh-ed25519 AAAAC3NzaC1...
```

Ela é cadastrada no GitHub.

---

## Chave Privada

Fica apenas no seu computador.

Nunca deve ser compartilhada.

Ela funciona como a chave da sua casa.

Quem possui essa chave pode provar sua identidade.

---

# Analogia: Cadeado e Chave

Imagine um cadeado.

Você entrega o cadeado (chave pública) para qualquer pessoa.

Mas apenas você possui a chave que abre esse cadeado (chave privada).

Assim funciona a criptografia de chave pública.

---

# Onde as chaves ficam armazenadas?

No Windows, normalmente em:

```
C:\Users\SeuNome\.ssh
```

Dentro dessa pasta você verá arquivos como:

```
id_ed25519
```

(chave privada)

e

```
id_ed25519.pub
```

(chave pública)

---

# Gerando uma chave SSH

Abra o Git Bash.

Digite:

```bash
ssh-keygen -t ed25519 -C "seuemail@exemplo.com"
```

Explicação:

* `ssh-keygen` → cria chaves SSH.
* `-t ed25519` → utiliza um algoritmo moderno e seguro.
* `-C` → adiciona um comentário, geralmente seu e-mail.

---

# O que acontecerá?

O Git perguntará:

```
Enter file in which to save the key
```

Normalmente basta pressionar **Enter**.

Depois perguntará:

```
Enter passphrase
```

Você pode:

* definir uma senha para proteger sua chave;
* ou pressionar Enter para deixar sem senha.

**Recomendação:** use uma senha forte se outras pessoas tiverem acesso ao seu computador.

---

# Arquivos criados

Após gerar a chave:

```
id_ed25519
```

É sua chave privada.

Nunca compartilhe.

---

```
id_ed25519.pub
```

É sua chave pública.

Essa será adicionada ao GitHub.

---

# Visualizando sua chave pública

Digite:

```bash
cat ~/.ssh/id_ed25519.pub
```

Será exibido algo parecido com:

```
ssh-ed25519 AAAAC3NzaC1l...
```

Copie todo esse conteúdo.

---

# Adicionando a chave ao GitHub

Entre no GitHub.

Depois:

```
Settings

↓

SSH and GPG Keys

↓

New SSH Key
```

Preencha:

Título:

```
Notebook Pessoal
```

Chave:

Cole a chave pública.

Clique em:

```
Add SSH Key
```

Pronto.

Agora o GitHub conhece sua chave pública.

---

# Testando a conexão

Digite:

```bash
ssh -T git@github.com
```

Na primeira conexão aparecerá:

```
Are you sure you want to continue?
```

Digite:

```
yes
```

Depois deverá aparecer uma mensagem semelhante a:

```
Hi usuario!

You've successfully authenticated...
```

Isso significa que a configuração está correta.

---

# O que é HTTPS?

Outra forma de acessar o GitHub é utilizando HTTPS.

Exemplo:

```
https://github.com/usuario/projeto.git
```

Ao enviar alterações, o GitHub solicitará autenticação.

Antigamente era possível usar senha.

Hoje isso não é mais permitido para operações Git.

Em vez disso, utiliza-se um **Personal Access Token (PAT)**.

---

# O que é um Personal Access Token?

É um código gerado pelo GitHub que substitui sua senha em operações via HTTPS.

Exemplo:

```
ghp_xxxxxxxxxxxxxxxxxxxxxxxxx
```

Esse token funciona como uma senha temporária e pode ter permissões específicas.

---

# Quando usar HTTPS?

HTTPS é útil quando:

* você está em um computador onde não deseja configurar SSH;
* precisa de uma configuração rápida;
* utiliza ferramentas que preferem HTTPS.

---

# SSH x HTTPS

| SSH                                                       | HTTPS                                                  |
| --------------------------------------------------------- | ------------------------------------------------------ |
| Usa chaves criptográficas                                 | Usa Token de Acesso                                    |
| Não solicita autenticação a cada envio (após configurado) | Pode solicitar autenticação dependendo da configuração |
| Mais comum entre desenvolvedores                          | Simples para iniciantes                                |
| Muito seguro                                              | Também é seguro quando usado com tokens                |

---

# O que é o SSH Agent?

O SSH Agent é um programa que mantém sua chave privada disponível na memória durante a sessão.

Assim, você não precisa informar sua senha toda vez que usar a chave.

Iniciar o agente:

```bash
eval "$(ssh-agent -s)"
```

Adicionar sua chave:

```bash
ssh-add ~/.ssh/id_ed25519
```

---

# Como trocar a URL do repositório

Ver URL atual:

```bash
git remote -v
```

Alterar para SSH:

```bash
git remote set-url origin git@github.com:usuario/projeto.git
```

Agora todas as operações usarão SSH.

---

# Como verificar se está usando SSH?

Digite:

```bash
git remote -v
```

Se aparecer algo parecido com:

```
git@github.com:
```

Você está utilizando SSH.

Se aparecer:

```
https://github.com
```

Está utilizando HTTPS.

---

# Cuidados importantes

Nunca envie para o GitHub:

* senhas;
* tokens;
* arquivos `.env`;
* chaves privadas;
* certificados;
* informações bancárias;
* dados pessoais sensíveis.

Esses arquivos podem ficar públicos e comprometer sua segurança.

---

# O que fazer se sua chave privada for comprometida?

1. Remova a chave da sua conta no GitHub.
2. Gere um novo par de chaves.
3. Adicione a nova chave pública ao GitHub.
4. Descarte a chave antiga.

Nunca reutilize uma chave comprometida.

---

# Boas práticas de segurança

✔ Utilize autenticação em dois fatores (2FA).

✔ Use uma senha forte na conta do GitHub.

✔ Não compartilhe sua chave privada.

✔ Revogue tokens que não utiliza mais.

✔ Mantenha o Git atualizado.

✔ Faça backup da sua chave privada em local seguro, se necessário.

---

# Erros comuns

❌ Enviar a chave privada para o GitHub.

❌ Publicar tokens em repositórios.

❌ Compartilhar senhas.

❌ Copiar comandos da internet sem entender o que fazem.

❌ Ignorar alertas de segurança do GitHub.

---

# Curiosidades

* O algoritmo **Ed25519** é atualmente uma das opções mais recomendadas para novas chaves SSH.
* É comum desenvolvedores utilizarem chaves diferentes para computadores pessoais e de trabalho.
* Plataformas como GitHub, GitLab e Bitbucket suportam autenticação via SSH.

---

# Resumo do capítulo

Neste capítulo você aprendeu:

* O que é autenticação.
* O que é criptografia.
* Como funciona o SSH.
* Diferença entre chave pública e privada.
* Como gerar uma chave SSH.
* Como adicionar a chave ao GitHub.
* Como testar a conexão.
* O que é HTTPS.
* O que é um Personal Access Token.
* Diferença entre SSH e HTTPS.
* O que é o SSH Agent.
* Boas práticas de segurança.

Agora seu ambiente está preparado para trabalhar com o GitHub de forma segura e profissional.

---

# Exercícios

1. Explique com suas palavras a diferença entre autenticação e criptografia.
2. Qual é a função da chave pública? E da chave privada?
3. Por que a chave privada nunca deve ser compartilhada?
4. Qual comando gera um novo par de chaves SSH?
5. Como visualizar sua chave pública?
6. O que é um Personal Access Token?
7. Em quais situações o HTTPS pode ser uma boa escolha?
8. Como verificar a URL remota de um repositório?
9. Quais são três boas práticas de segurança ao usar Git e GitHub?
10. O que você faria se suspeitasse que sua chave privada foi comprometida?

---

# Projeto Prático

Configure autenticação por SSH em sua conta do GitHub:

1. Gere um novo par de chaves SSH.
2. Adicione a chave pública ao GitHub.
3. Teste a conexão com `ssh -T git@github.com`.
4. Crie um novo repositório.
5. Configure o repositório remoto para usar SSH.
6. Faça um commit e envie-o utilizando `git push`.

Ao concluir esse exercício, você terá configurado um ambiente de desenvolvimento semelhante ao utilizado por equipes profissionais.

---

## Próximo capítulo

No **Capítulo 8**, entraremos em um dos assuntos mais importantes do Git: **os comandos essenciais**. Você aprenderá em profundidade comandos como `git status`, `git add`, `git commit`, `git log`, `git diff`, `git restore`, `git rm`, `git mv`, `git show`, `git blame` e muitos outros, entendendo não apenas **como** usá-los, mas **o que acontece internamente** quando cada comando é executado. Esse será o ponto em que você começará a dominar o Git de forma prática e profissional.
