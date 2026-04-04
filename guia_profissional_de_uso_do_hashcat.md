# Guia Profissional de Uso do Hashcat

## 1. Introdução

O Hashcat é uma das ferramentas mais poderosas para quebra de hashes (password cracking), amplamente utilizada em testes de intrusão (pentest), auditorias de segurança e pesquisas forenses.

Este guia apresenta práticas profissionais para uso eficiente, seguro e otimizado da ferramenta.

---

## 2. Conceitos Fundamentais

### 2.1 O que é um hash?
Um hash é uma representação criptográfica de dados, geralmente usada para armazenar senhas de forma segura.

Exemplos:
- MD5
- SHA1
- SHA256
- bcrypt

### 2.2 Tipos de ataque

- **Brute Force**: Testa todas as combinações possíveis
- **Dictionary Attack**: Usa listas de palavras
- **Mask Attack**: Define padrões
- **Rule-based Attack**: Aplica mutações em palavras

---

## 3. Instalação

### Linux (Kali/Ubuntu)
```bash
sudo apt update
sudo apt install hashcat
```

### Verificar instalação
```bash
hashcat --help
```

---

## 4. Identificação de Hashes

Antes de usar o Hashcat, identifique o tipo de hash:

Ferramentas úteis:
- hashid
- hash-identifier

Exemplo:
```bash
hashid hash.txt
```

---

## 5. Estrutura Básica de Comando

```bash
hashcat -m <tipo_hash> -a <modo_ataque> <arquivo_hash> <wordlist>
```

### Parâmetros importantes:
- `-m`: tipo de hash
- `-a`: modo de ataque
- `-o`: arquivo de saída
- `--force`: ignora warnings (use com cuidado)
- `--status`: mostra progresso

---

## 6. Modos de Ataque

### 6.1 Dictionary Attack
```bash
hashcat -m 0 -a 0 hashes.txt rockyou.txt
```

### 6.2 Brute Force
```bash
hashcat -m 0 -a 3 hashes.txt ?a?a?a?a?a?a
```

### 6.3 Mask Attack
```bash
hashcat -m 0 -a 3 hashes.txt ?l?l?l?d?d
```

### 6.4 Rule-based Attack
```bash
hashcat -m 0 -a 0 hashes.txt rockyou.txt -r rules/best64.rule
```

---

## 7. Otimização de Performance

### 7.1 Uso de GPU
Hashcat é otimizado para GPU.

Verifique dispositivos:
```bash
hashcat -I
```

### 7.2 Ajustes de workload
```bash
hashcat -w 3
```

Níveis:
- 1: baixo
- 2: médio
- 3: alto
- 4: máximo

### 7.3 Monitoramento
```bash
hashcat --status --status-timer=10
```

---

## 8. Uso Profissional de Wordlists

### Boas práticas:
- Use wordlists relevantes ao alvo
- Combine listas
- Crie listas personalizadas

Ferramentas auxiliares:
- crunch
- cupp

---

## 9. Regras (Rules)

Regras aumentam drasticamente a eficiência.

Exemplo:
```bash
hashcat -m 0 -a 0 hashes.txt wordlist.txt -r best64.rule
```

Tipos de mutação:
- Adição de números
- Substituições (leet)
- Capitalização

---

## 10. Sessões e Recuperação

Salvar sessão:
```bash
hashcat --session teste
```

Restaurar:
```bash
hashcat --restore
```

---

## 11. Organização Profissional

Estrutura recomendada:

```
project/
 ├── hashes/
 ├── wordlists/
 ├── rules/
 ├── outputs/
 └── sessions/
```

---

## 12. Boas Práticas de Pentest

- Sempre tenha autorização
- Documente tudo
- Não sobrecarregue sistemas
- Use ambientes controlados

---

## 13. Troubleshooting

### Problemas comuns:

- "No devices found"
  - Verifique drivers GPU

- Baixa performance
  - Ajuste workload
  - Use GPU adequada

---

## 14. Dicas Avançadas

- Combine masks com rules
- Use ataques híbridos (-a 6, -a 7)
- Priorize ataques inteligentes antes de brute force

---

## 15. Conclusão

O uso profissional do Hashcat depende de estratégia, otimização e entendimento do contexto do alvo. Ferramentas são apenas parte do processo — o diferencial está na abordagem.

---

## 16. Referências

- Documentação oficial do Hashcat
- SecLists (wordlists)
- OWASP Testing Guide

