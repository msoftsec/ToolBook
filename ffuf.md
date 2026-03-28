# 📚 Guia Profissional de Uso do FFUF em Pentest

## 🔥 Introdução

O **ffuf (Fuzz Faster U Fool)** é uma ferramenta de fuzzing extremamente rápida e flexível, amplamente utilizada em testes de intrusão (pentest) para:

* Descoberta de diretórios e arquivos ocultos
* Fuzzing de parâmetros (GET/POST)
* Ataques de brute force em login
* Descoberta de virtual hosts (vhosts)
* Testes de APIs

---

# 🧠 Conceitos Fundamentais

## 🔑 Palavra-chave: FUZZ

O `FUZZ` é um placeholder que será substituído pelos valores da wordlist.

Exemplo:

```
http://site.com/FUZZ
```

---

## 📁 Wordlists

Local comum no Kali:

```
/usr/share/wordlists/
```

Exemplos:

* dirb/common.txt
* dirbuster/directory-list-2.3-medium.txt
* rockyou.txt

---

# 🚀 Uso Básico

## 🔍 Descoberta de diretórios

```
ffuf -u http://target/FUZZ -w wordlist.txt
```

---

## 📂 Descobrir diretórios com filtro de status

```
ffuf -u http://target/FUZZ -w wordlist.txt -mc 200,301,302
```

---

## 🚫 Filtrar respostas irrelevantes (essencial)

### 🔹 Filtrar por tamanho

```
ffuf -u http://target/FUZZ -w wordlist.txt -fs 1234
```

### 🔹 Filtrar por palavras

```
ffuf -u http://target/FUZZ -w wordlist.txt -fw 50
```

---

# ⚡ Descoberta Avançada

## 🔥 Buscar arquivos com extensão

```
ffuf -u http://target/FUZZ -w wordlist.txt -e .php,.txt,.bak,.zip
```

---

## 🌐 Descoberta em subdiretórios

```
ffuf -u http://target/admin/FUZZ -w wordlist.txt
```

---

## 🧠 Recursividade

```
ffuf -u http://target/FUZZ -w wordlist.txt -recursion -recursion-depth 2
```

---

# 🔐 Fuzzing de Parâmetros

## 🔹 GET

```
ffuf -u "http://target/page.php?id=FUZZ" -w wordlist.txt
```

---

## 🔹 POST

```
ffuf -u http://target/login \
-X POST \
-d "user=admin&pass=FUZZ" \
-w passwords.txt \
-H "Content-Type: application/x-www-form-urlencoded"
```

---

# 🔥 Ataque de Login (Brute Force Profissional)

## 🧪 Passo 1: Descobrir padrão de falha

Envie uma requisição manual e observe:

* tamanho da resposta
* conteúdo
* status code

---

## 🧪 Passo 2: Executar ataque com filtro

```
ffuf -u http://target/login \
-X POST \
-d "user=admin&pass=FUZZ" \
-w passwords.txt \
-fs 4523
```

---

## 🧠 Alternativa: Match por sucesso

```
ffuf -u http://target/login \
-X POST \
-d "user=admin&pass=FUZZ" \
-w passwords.txt \
-mr "Logout"
```

---

# ⚙️ Headers e Cookies

## 🔹 Adicionar Header

```
ffuf -u http://target/FUZZ -w wordlist.txt \
-H "Authorization: Bearer TOKEN"
```

---

## 🔹 Usar Cookie

```
ffuf -u http://target/FUZZ -w wordlist.txt \
-H "Cookie: session=abc123"
```

---

# 🌐 Virtual Host Fuzzing

```
ffuf -u http://target/ \
-w wordlist.txt \
-H "Host: FUZZ.target.com"
```

---

# 📊 Filtros e Matchers (Muito Importante)

## ✔️ Matchers (mostrar resultados)

* `-mc` → status code
* `-mr` → regex
* `-ms` → tamanho

## ❌ Filters (remover resultados)

* `-fc` → status code
* `-fr` → regex
* `-fs` → tamanho
* `-fw` → palavras

---

# ⚡ Performance

## 🔥 Threads

```
-t 50
```

---

## ⏱️ Delay (evitar bloqueio)

```
-p 0.1
```

---

# 💾 Output

## 🔹 Salvar resultado

```
ffuf -u http://target/FUZZ -w wordlist.txt -o result.json -of json
```

---

# 🧠 Técnicas Profissionais

## ✔️ Sempre filtrar respostas

Nunca rode sem:

* `-fs`
* ou `-mc`

---

## ✔️ Comparar respostas antes

Use:

* navegador
* Burp Suite

---

## ✔️ Enumerar primeiro, explorar depois

Fluxo ideal:

1. Descobrir diretórios
2. Descobrir arquivos
3. Testar parâmetros
4. Explorar vulnerabilidades

---

## ✔️ Usar múltiplas wordlists

* pequenas (rápidas)
* médias
* grandes (apenas se necessário)

---

# 🚨 Erros Comuns

## ❌ Não usar -w

Erro:

```
Either -w or --input-cmd flag is required
```

---

## ❌ Não usar FUZZ

```
http://site.com/test   ❌
http://site.com/FUZZ   ✅
```

---

## ❌ Não filtrar respostas

Resultado:

* muito ruído
* falso positivo

---

# 🔥 Exemplos Reais

## 🧪 Descobrir diretórios

```
ffuf -u http://target/FUZZ -w common.txt -mc 200,301,302
```

---

## 🧪 Login brute force

```
ffuf -u http://target/login \
-X POST \
-d "user=admin&pass=FUZZ" \
-w passwords.txt \
-fs 4523 \
-t 40
```

---

## 🧪 API fuzzing

```
ffuf -u "http://target/api/user?id=FUZZ" -w ids.txt -mc 200
```

---

# 🚀 Conclusão

O ffuf é uma ferramenta extremamente poderosa quando usada corretamente.

## 🔑 Segredos do uso profissional:

* ✔️ Sempre filtrar respostas
* ✔️ Entender o comportamento da aplicação
* ✔️ Não confiar apenas em status code
* ✔️ Usar tamanho e conteúdo como base
* ✔️ Combinar com análise manual

---

# 🧠 Próximo nível

Para evoluir ainda mais:

* Automatizar com scripts
* Integrar com Burp Suite
* Usar múltiplos pontos FUZZ
* Trabalhar com CSRF tokens

---

## ⚡ Resumo final

> O sucesso com ffuf não está na força bruta, mas na **análise inteligente da resposta**.

---

Se quiser, posso te montar um **laboratório completo de pentest (com ffuf + Hydra + Burp)** pra você treinar como um profissional 🔥
