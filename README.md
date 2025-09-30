# whmcs-woovi-gateway
Integração completa de pagamentos PIX via Woovi (antiga OpenPix) para WHMCS, com geração de QR Code na fatura e baixa automática via webhook.
<p align="center">
  <a href="https://www.youtube.com/c/samucatutoriais">
    <img src="https://i.imgur.com/rPBBLm5.png" alt="Logo de Samuel de Sousa Santos" width="200"/>
  </a>
</p>

# Módulo de Gateway Woovi (OpenPix) para WHMCS

<p align="center">
  Um módulo de pagamento PIX completo e robusto para a plataforma WHMCS, utilizando a API da Woovi.
</p>

<p align="center">
  <img src="https://www.whmcs.com/images/logo/whmcs-logo.png" alt="Logo do WHMCS" height="40">
  &nbsp;&nbsp;➕&nbsp;&nbsp;
  <img src="https://developers.woovi.com/img/icons/woovi.svg" alt="Logo da Woovi" height="40">
</p>

---

### 👤 Créditos

Este projeto foi desenvolvido em parceria com:

* **Samuel de Sousa Santos**
* **YouTube:** [https://www.youtube.com/c/samucatutoriais](https://www.youtube.com/c/samucatutoriais)
* **Contato Comercial:** samucamg@gmail.com

---

### ✨ Funcionalidades

* **Geração de PIX na Fatura:** Gera dinamicamente um QR Code e um código "PIX Copia e Cola" na página da fatura do cliente.
* **Baixa Automática:** Utiliza webhooks para processar a confirmação de pagamento e marcar a fatura como "Paga" automaticamente, sem intervenção manual.
* **Segurança HMAC:** Implementa o método de validação de assinatura HMAC recomendado pela Woovi, garantindo que apenas notificações legítimas sejam processadas.
* **Ambiente de Testes:** Permite alternar facilmente entre o ambiente de produção e o sandbox da Woovi.
* **Prevenção de Duplicidade:** O módulo verifica se já existe uma cobrança para uma fatura antes de tentar criar uma nova, permitindo que o cliente recarregue a página sem gerar erros.

---

### 🚀 Guia de Instalação e Configuração

Siga estes três passos para ter o módulo funcionando em seu WHMCS.

#### Parte 1: Configuração na Plataforma Woovi (OpenPix)

Primeiro, precisamos obter as chaves necessárias no painel da Woovi.

1. **Crie sua Conta:** Se ainda não tiver, crie sua conta na [plataforma Woovi/OpenPix](https://woovi.com/).

2. **Crie uma Aplicação (API Master):**
   * No painel, navegue até a seção de **API/Plugins**.
   * Crie uma nova aplicação com um nome claro, como "Gateway WHMCS".
   * No momento da criação, a Woovi irá gerar e exibir sua **Chave da Aplicação (AppID)**. Esta é uma chave longa e única (Ex: `Q2xpZW50X0lkX...`).
   * **Copie e guarde esta chave em um local seguro.** Ela só é exibida uma vez.

3. **Crie o Webhook:**
   * Ainda na seção de API/Plugins, crie um novo **Webhook**.
   * **URL:** Insira a URL completa para o arquivo de callback: `https://[SEU_DOMINIO_WHMCS.COM]/modules/gateways/callback/woovipix.php`.
   * **Evento:** Selecione o evento `Cobrança paga` (`CHARGE_COMPLETED`).
   * Após criar, veja seus **detalhes** e copie a **`HMAC Secret Key`**.

#### Parte 2: Instalação do Módulo no WHMCS

1. **Faça o Upload dos Arquivos:**
   * Envie o arquivo `woovipix.php` para o diretório `/modules/gateways/`.
   * Crie a pasta `callback` dentro de `/modules/gateways/`.
   * Envie o segundo arquivo `woovipix.php` (do callback) para a pasta `/modules/gateways/callback/`.

#### Parte 3: Configuração no Painel do WHMCS

1. **Ative o Gateway:** Em "Configuração" > "Pagamentos" > "Módulos de Pagamento", encontre e ative o "Woovi PIX".

2. **Insira as Chaves:**
   * **Woovi AppID (Chave da Aplicação):** Cole a chave longa (AppID) da API.
   * **Webhook HMAC Secret Key:** Cole a chave HMAC do webhook.
   * **Modo Sandbox:** Marque esta caixa para realizar testes.

3. **Salve as Alterações.**

Pronto! 🎉 O gateway está configurado.

---

### 🧠 Aprendizados do Desenvolvimento

Durante a criação deste módulo, enfrentamos alguns desafios que serviram como grandes aprendizados:

* **Dois Métodos de Segurança de Webhook:** A descoberta mais crucial foi que a Woovi oferece dois sistemas de validação distintos. A falha inicial foi tentar usar o método de assinatura de API (`Client Secret`) em um webhook que exigia o método de validação **HMAC** (`HMAC Secret Key`). Alinhar o código ao método correto resolveu os erros `401 Unauthorized`.

* **Prevenção de Cobranças Duplicadas:** Implementamos a lógica de **"buscar antes de criar"**. O módulo primeiro verifica via `GET` se uma cobrança já existe antes de tentar criar uma nova via `POST`, evitando erros de duplicidade.

* **Carregamento de Funções do WHMCS:** Um erro `500 Internal Server Error` no callback revelou a necessidade de incluir manualmente `require_once 'includes/gatewayfunctions.php';` para que scripts externos tivessem acesso às funções de gateway.

* **Múltiplos Eventos de Webhook:** O script final foi tornado flexível para entender e processar os diferentes eventos de pagamento bem-sucedido que a Woovi pode enviar (`CHARGE_COMPLETED` e `TRANSACTION_RECEIVED`).

---

### 📁 Arquivos do Módulo

* `woovipix.php` - O arquivo principal do gateway (configuração e exibição na fatura).
* `callback/woovipix.php` - O endpoint do webhook (recebimento e processamento dos pagamentos).

---

### 📄 Licença

Este projeto é de código aberto e pode ser utilizado e modificado livremente.
