# **RELATÓRIO TÉCNICO–[SLIDE](https://www.canva.com/design/DAG7BvZ5l2o/PUiCnrtA2FmGZZvW6KkyHQ/edit?utm_content=DAG7BvZ5l2o&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)**

# RELATÓRIO TÉCNICO: ANÁLISE DE SEGURANÇA (ESP32)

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



## 7. Conclusão
A análise comprovou que o código de exemplo, embora funcional, é **inseguro**. A ausência de autenticação permite que terceiros controlem o dispositivo (Risco Alto) e a falha no tratamento de memória permite derrubar o sistema facilmente (Risco Médio).

Recomenda-se a implementação de login/senha e limites no buffer de leitura para mitigar esses problemas.
