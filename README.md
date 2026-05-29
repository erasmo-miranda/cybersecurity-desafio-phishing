# Desafio de Projeto: Criando um Phishing no Kali Linux com SEToolkit

Repositório desenvolvido para a entrega do desafio prático do curso de Engenharia Social na plataforma DIO.

## 🎯 Objetivo do Laboratório
O objetivo desta atividade foi simular um ataque de engenharia social utilizando a técnica de Phishing para clonagem de páginas web. O laboratório visa compreender como cibercriminosos estruturam páginas falsas para capturar credenciais, permitindo o desenvolvimento de defesas e auditorias de segurança mais eficientes.

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **Sistema Operacional:** Kali Linux (Ambiente de Testes)
* **Ferramenta Principal:** SEToolkit (Social-Engineer Toolkit)
* **Página Alvo para Simulação:** Interface de Login do Facebook

---

## 🚀 Sequência Prática Executada (Passo a Passo)

### 1. Inicialização do SEToolkit no Kali Linux
O laboratório foi iniciado acessando o terminal como superusuário (`sudo su`) para obter os privilégios necessários. Em seguida, foi executado o comando `setoolkit` para carregar o menu principal da ferramenta de Engenharia Social.

![Acesso ao terminal e inicialização do SEToolkit](./print1.png)

---

### 2. Clonagem e Execução do Phishing do Facebook
Utilizando o vetor de ataque *Website Attack Vectors* e a opção de *Credential Harvester*, a página oficial de autenticação do Facebook foi clonada no servidor local. Abaixo, é possível visualizar a página falsa idêntica à original ativa no navegador para o teste de engenharia social.

![Interface clonada do Facebook em execução](./print2.png)

---

### 3. Interceptação e Captura de Credenciais (Harvesting)
Com a página ativa, foi realizada uma simulação de inserção de dados no formulário. O terminal do SEToolkit interceptou com sucesso a requisição `POST`, exibindo em tempo real os parâmetros capturados e as credenciais inseridas no ambiente de teste.

![Dados e credenciais capturados no console](./print3.png)

---

## 🛡️ Métodos de Mitigação e Defesa
Para proteger os usuários e as infraestruturas organizacionais contra ataques de Phishing, as seguintes medidas são fundamentais:
* **Autenticação de Dois Fatores (2FA/MFA):** Garante a segurança da conta mesmo se a senha estática for capturada pelo atacante.
* **Verificação Atenta de URLs:** Treinamentos de conscientização para que os usuários chequem o domínio no navegador antes de digitar dados sensíveis.
* **Filtros Antispam e Proxies de Segurança:** Bloqueio automatizado de e-mails suspeitos e de acessos a IPs diretos não confiáveis na rede corporativa.

---
*Projeto prático realizado por Erasmo Miranda para a Formação Cybersecurity da DIO.*