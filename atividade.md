# RELATÓRIO TÉCNICO: ANÁLISE DE SEGURANÇA (ESP32) [SLIDE](https://www.canva.com/design/DAG7BvZ5l2o/PUiCnrtA2FmGZZvW6KkyHQ/edit?utm_content=DAG7BvZ5l2o&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

**Disciplina:** Segurança em IoT  
**Módulo:** Semana 09  
**Grupo:** 04  
**Integrantes:** Antônio André, Breno Silva, Diego Figueiredo, Henrique Diniz, Messias Olivindo, Reimar Filho, Yuri Boczar.

## 1. Introdução
Este relatório apresenta a análise de segurança de um sistema IoT (ESP32 como servidor Web). O objetivo é identificar falhas no código, demonstrar ataques práticos e avaliar os riscos, cumprindo os requisitos da atividade da Semana 09.

## 2. Descrição do Sistema
O sistema analisado é um ESP32 conectado via Wi-Fi, operando como servidor web.
* **Funcionamento:** O usuário acessa o IP do dispositivo no navegador e utiliza botões para ligar/desligar pinos (GPIOs).
* **Código:** Utiliza a biblioteca `WiFi.h` e processa as requisições HTTP concatenando caracteres em uma variável do tipo `String`.

## 3. Análise Estática (Pontos Fracos no Código)
A inspeção do código revelou três vulnerabilidades principais que comprometem a segurança:

1.  **Ausência de Autenticação:** O sistema não exige login ou senha. Qualquer dispositivo conectado à mesma rede Wi-Fi pode enviar comandos e controlar o ESP32.
2.  **Comunicação sem Criptografia:** O uso do protocolo HTTP (texto puro) permite que um atacante na rede capture os dados trafegados.
3.  **Gerenciamento Inseguro de Memória:** O código armazena a requisição inteira em uma variável `String` sem limitar o tamanho. Isso torna o sistema vulnerável a travamentos por falta de memória RAM.

## 4. Ataques Identificados
Com base nas falhas acima, detalhamos dois ataques possíveis e realizáveis.

### 4.1. Ataque 1: Controle via Link Malicioso (CSRF)
Este ataque explora a **falta de autenticação**. O atacante cria um link que, quando aberto pela vítima na mesma rede, envia um comando ao ESP32 sem ela saber.

**Passo a Passo:**
1.  O atacante cria um arquivo HTML com uma imagem oculta apontando para o comando do ESP32: `<img src="http://IP-DO-ESP32/26/on" style="display:none">`.
2.  O atacante envia o link desse arquivo para uma pessoa que está na mesma rede Wi-Fi.
3.  Ao abrir o link, o navegador da vítima tenta carregar a "imagem" e dispara o comando `GET /26/on`.
4.  O ESP32 executa a ação (ex: liga o relé) automaticamente.

**Análise de Risco:**
* **Probabilidade (Média):** Fácil execução, mas depende da interação da vítima (clicar no link).
* **Impacto (Alto):** Permite controle total do dispositivo (abrir portões, desligar máquinas) sem precisar da senha da rede.
* **Risco Resultante: ALTO.**

### 4.2. Ataque 2: Negação de Serviço (DoS)
Este ataque explora o **gerenciamento inseguro de memória**. O atacante sobrecarrega o ESP32 até ele travar.

**Passo a Passo:**
1.  O atacante identifica o IP do ESP32 na rede.
2.  Utiliza um script simples no terminal para enviar centenas de requisições simultâneas:
    `for i in $(seq 1 200); do curl -s "http://IP-DO-ESP32/" & done`
3.  O ESP32 tenta armazenar todos os pedidos na memória RAM (variável `String`).
4.  A memória se esgota ou o processador não consegue responder a tempo, causando reinicialização ou travamento.

**Análise de Risco:**
* **Probabilidade (Média):** Pode ser feito por qualquer um na rede com conhecimentos básicos de terminal.
* **Impacto (Médio):** O sistema fica indisponível temporariamente, mas volta ao normal após reiniciar.
* **Risco Resultante: MÉDIO.**

## 5. Tabela Consolidada de Riscos

| Título do Ataque | Probabilidade | Impacto | Risco |
| :--- | :---: | :---: | :---: |
| **1. Controle via Link Falso (CSRF)** | Média | Alto | **ALTO** |
| **2. Travamento por Excesso de Pedidos (DoS)** | Média | Médio | **MÉDIO** |

## 6. Evidências Práticas (Análise Dinâmica)

Para verificar se análise foi feita corretamente, segue o registro do circuito montado

<div align="center">

<sup>Figura 1: Imagem do circuito montado</sup>

<img src="./circuito.png" />

<sup>Fonte: Material produzido pelos autores</sup>

</div>

### 6.1. Execução do Ataque CSRF (Prova de Conceito)

Para comprovar a vulnerabilidade, foi desenvolvido e executado um *exploit* simulando um cenário real de ataque. Abaixo, o detalhamento da execução:

**1. Preparação do Payload**
Foi criado um artefato malicioso (`ataque.html`) contendo uma instrução oculta via tag de imagem (`<img>`). Esta tag foi configurada para forçar uma requisição HTTP GET ao IP do ESP32 assim que a página fosse carregada.

*Código utilizado no teste:*
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Teste de Ataque CSRF</title>
  </head>
  <body>
    <h1>Teste de Ataque ao ESP32</h1>

    <!-- Requisição automática para ligar o GPIO 26 -->
    <img src="http://10.128.0.146/27/on" style="display:none">

  </body>
</html>

```

2. **Vetor de Entrega** 
O arquivo foi hospedado em um servidor web temporário (utilizando a ferramenta Live Server na porta 5500) para simular uma página externa acessível pela vítima.

3. **Resultado da Execução** 
Ao acessar a URL maliciosa através de um navegador na mesma rede Wi-Fi:

- O navegador enviou a requisição GET /26/on automaticamente em segundo plano.

- O ESP32 processou o comando sem exigir autenticação.

- Confirmação: O LED conectado ao GPIO 26 foi acionado imediatamente, comprovando a falha de segurança e o sucesso da exploração.

**Segue o link do vídeo do teste:** [Link](https://drive.google.com/file/d/1MvlhvnjgmYvdW690AJfzzEIKNfWEYip5/view)

### 6.2. Execução do Ataque DoS (Prova de Conceito)

Para validar a instabilidade do servidor web frente a múltiplas conexões, foi realizado um teste de estresse utilizando o protocolo HTTP. Abaixo, o detalhamento da execução:

**1. Metodologia e Ferramentas**
Utilizou-se o utilitário de linha de comando `curl` (em ambiente Linux/WSL) para gerar tráfego massivo. O alvo foi o endereço IP do ESP32 (`192.168.0.50`) identificado previamente na rede.

**2. Script de Exploração**
O ataque consistiu na execução de um *script* em Bash que dispara 200 requisições simultâneas em paralelo, visando saturar o *buffer* de recepção e a pilha de conexões do microcontrolador.

*Comando executado:*
```bash
for i in $(seq 1 200); do
  curl -s "[http://192.168.0.50/](http://192.168.0.50/)" &
done
wait
```
3. **Resultado da Execução** Durante a execução do script, observou-se o seguinte comportamento no ESP32:

- Indisponibilidade Imediata: O servidor web parou de responder a acessos legítimos.

- Esgotamento de Recursos: O Monitor Serial indicou falhas na alocação de memória ou timeout nas respostas.

- Reinicialização: O dispositivo travou completamente e foi reiniciado automaticamente pelo Watchdog Timer (WDT), confirmando a eficácia do ataque de Negação de Serviço.

**Segue o link do vídeo do teste:** [Link](https://drive.google.com/file/d/1qYsJePZqEIOGn7D92nUdgrHWHC-VXLzQ/view)

## 7. Conclusão
A análise comprovou que o código de exemplo, embora funcional, é **inseguro**. A ausência de autenticação permite que terceiros controlem o dispositivo (Risco Alto) e a falha no tratamento de memória permite derrubar o sistema facilmente (Risco Médio).

Recomenda-se a implementação de login/senha e limites de leitura para mitigar esses problemas.

## 8. Contribuição dos Integrantes

| Integrante | Responsabilidade |
| :--- | :--- |
| **Antônio** | Introdução e descrição do sistema analisado |
| **Breno** | Slides apresentação |
| **Diego** | Vulnerabilidades identificadas |
| **Henrique** | Ataques identificados |
| **Messias** | Tabela consolidada de ataques e teste |
| **Reimar** | Montagem em protoboard e código |
| **Yuri** | Conclusão |
