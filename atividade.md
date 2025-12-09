# **RELATÓRIO TÉCNICO–[SLIDE](https://www.canva.com/design/DAG7BvZ5l2o/PUiCnrtA2FmGZZvW6KkyHQ/edit?utm_content=DAG7BvZ5l2o&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)**

## **ANÁLISE DE VULNERABILIDADES EM UM SISTEMA IoT BASEADO EM ESP32**

**Disciplina:** Segurança em IoT  
 **Módulo:** Semana 09  
 **Grupo:** Grupo 04  
 **Integrantes:** Antônio André, Breno Silva, Diego Figueiredo, Henrique Diniz, Messias Olivindo, Reimar Filho, Yuri Boczar

## **1\. INTRODUÇÃO**

Com o avanço das tecnologias de Internet das Coisas (IoT), dispositivos embarcados como o ESP32 passaram a ser amplamente utilizados em aplicações de automação, monitoramento e controle remoto. Apesar das facilidades proporcionadas, a falta de mecanismos básicos de segurança nesses dispositivos pode expor sistemas inteiros a riscos significativos.

Este relatório tem como objetivo apresentar uma **análise de vulnerabilidades de um sistema IoT baseado em ESP32 com servidor web local**, identificar **pontos fracos no código**, descrever **dois tipos de ataques possíveis**, estimar seus **níveis de impacto e risco**, além de organizar os resultados em uma **tabela consolidada**, conforme solicitado na atividade da Semana 09\.

## **2\. DESCRIÇÃO DO SISTEMA ANALISADO**

O sistema avaliado consiste em um **microcontrolador ESP32** conectado a uma rede Wi-Fi local, operando como um **servidor web HTTP na porta 80**. A interface web permite o controle remoto de dois pinos GPIO, responsáveis por acionar cargas (como LEDs ou relés).

O usuário acessa o sistema por meio de um navegador web, digitando o endereço IP atribuído ao ESP32. A página exibida apresenta botões que enviam requisições do tipo `GET` para os endpoints configurados no código, responsáveis por ligar ou desligar os pinos.

O código analisado utiliza a biblioteca `WiFi.h` e a classe `WiFiServer`, com leitura manual da requisição HTTP e concatenação dos dados em uma variável do tipo `String`.

## **3\. VULNERABILIDADES IDENTIFICADAS**

A análise estática do código permitiu identificar diversas fragilidades de segurança, descritas a seguir:

* **Ausência de autenticação:** o sistema não exige usuário, senha ou qualquer outro mecanismo de verificação de identidade para acesso à interface.

* **Comunicação sem criptografia:** a comunicação ocorre via HTTP, com dados trafegando em texto puro na rede.

* **Leitura insegura de requisições:** a requisição HTTP é armazenada em uma variável do tipo 	 sem limite de tamanho.

* **Risco de esgotamento de memória:** o uso de `String` dinâmico favorece fragmentação de memória no microcontrolador.

* **Credenciais de Wi-Fi embutidas no código:** o SSID e a senha da rede estão gravados diretamente no firmware.

Essas vulnerabilidades caracterizam falhas graves de segurança típicas de sistemas IoT com baixo nível de proteção.

## **4\. ATAQUES IDENTIFICADOS**

### **4.1 Ataque 1 — Controle não autorizado via CSRF**

Este ataque explora a **ausência de autenticação** no servidor do ESP32. Como não há verificação de identidade, qualquer dispositivo conectado à mesma rede pode enviar requisições válidas ao servidor.

Além disso, páginas externas podem disparar automaticamente comandos usando requisições do tipo `GET`, através de imagens invisíveis ou scripts, caracterizando um ataque de **Cross-Site Request Forgery (CSRF)**.

Dessa forma, o atacante pode acionar os pinos do ESP32 indiretamente, fazendo com que LEDs, relés, motores ou outros dispositivos sejam ligados ou desligados sem o consentimento do usuário.

* **Probabilidade:** Média

* **Impacto:** Alto

* **Risco:** Alto

### **4.2 Ataque 2 — Negação de Serviço (DoS)**

Este ataque explora o **tratamento inseguro da requisição HTTP**. O servidor acumula os dados recebidos em uma variável do tipo `String`, sem qualquer limitação de tamanho ou verificação de integridade.

Um atacante pode enviar requisições propositalmente longas ou lentas, mantendo múltiplas conexões abertas ao mesmo tempo. Isso provoca:

* Alto consumo de memória RAM;

* Travamentos do microcontrolador;

* Possíveis reinicializações automáticas.

Como consequência, o dispositivo fica **indisponível para os usuários legítimos**, caracterizando um ataque de **Negação de Serviço (DoS)**.

* **Probabilidade:** Baixa a Média

* **Impacto:** Médio a Alto

* **Risco:** Médio

### **4.3 Ataque 3 — Exposição de credenciais via acesso físico**

As credenciais da rede Wi-Fi estão embutidas diretamente no código-fonte do sistema. Em caso de acesso físico ao dispositivo, um atacante pode extrair o firmware e recuperar essas informações.

Isso pode resultar no comprometimento total da rede local, permitindo novos ataques contra outros dispositivos conectados.

* **Probabilidade:** Baixa

* **Impacto:** Alto

* **Risco:** Médio

## **5\. TABELA CONSOLIDADA DE ATAQUES**

| Título do Ataque | Impacto | Risco |
| ----- | ----- | ----- |
| Controle não autorizado via CSRF no ESP32 | Alto | Alto |
| Negação de serviço por requisições HTTP maliciosas | Médio | Médio |
| Exposição de credenciais via extração de firmware | Alto | Médio |

Os ataques foram organizados em ordem decrescente de risco, do mais crítico para o menos crítico.

## **6\. RECOMENDAÇÕES DE SEGURANÇA**

Para mitigar os riscos identificados, recomenda-se:

* Implementação de **autenticação por usuário e senha**;

* Utilização de **HTTPS/TLS** para comunicação criptografada;

* Definição de **limites de tamanho para requisições HTTP**;

* Substituição de `String` dinâmico por **buffers fixos (`char[]`)**;

* Proteção das credenciais da rede e restrição de acesso físico ao dispositivo;

* Isolamento do ESP32 em uma **rede separada para IoT (VLAN)**.

## **7\. CONCLUSÃO**

A análise realizada demonstrou que, embora o ESP32 seja uma plataforma poderosa para aplicações de Internet das Coisas, a ausência de mecanismos básicos de segurança pode tornar o sistema altamente vulnerável a ataques.

Foram identificadas falhas críticas de autenticação, comunicação e gerenciamento de memória, permitindo ataques como **controle não autorizado** e **negação de serviço**, além do risco de **comprometimento da rede Wi-Fi**.

**LINK DO VIDEO:** https://drive.google.com/drive/folders/1Kf8S9n3Gsj1P43rfGVbKle4aS_3H3azE?usp=sharing

Portanto, conclui-se que a segurança deve ser tratada como parte fundamental do desenvolvimento de sistemas IoT, desde as fases iniciais do projeto.

## **8.Ir além**  
Código para ataque CSRF 

```  
\<\!DOCTYPE html\>  
\<html\>  
  \<head\>  
    \<meta charset="UTF-8"\>  
    \<title\>Teste de Ataque CSRF\</title\>  
  \</head\>  
  \<body\>  
    \<h1\>Teste de Ataque ao ESP32\</h1\>

    \<\!-- Requisição automática para ligar o GPIO 26 \--\>  
    \<img src="http://IP\_DO\_ESP32/26/on" style="display:none"\>

  \</body\>  
\</html\>  
```

Antônio \- Introdução e descrição do sistema analisado  
Breno \- Slides apresentação  
Diego \- Vulnerabilidades identificadas  
Henrique \- Ataques identificados  
Messias \- Tabela consolidada de ataques  
Reimar \- Montagem e na protoboard e código  
Yuri \- Conclusão
