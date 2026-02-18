# Projeto de WEBI

# Bicho Solto - Sistema de Gestão de Hotel Pet

**Disciplina:** CSI606 - Sistemas WEB I
**Aluno:** Milliany Rodrigues de Morais
**Matrícula:** 19.2.8157

---

## Sobre o Projeto

Este trabalho apresenta o Bicho Solto, um sistema web voltado para a automação de processos em hotelaria pet. A aplicação visa mitigar problemas como a descentralização das informações e a morosidade de reservas manuais.

Ao substituir o agendamento informal por uma interface estruturada, o sistema oferece maior controle administrativo e confiabilidade. O desenvolvimento teve foco central na usabilidade e integridade dos dados, utilizando validações em tempo real para prevenir erros de entrada e assegurar a consistência das transações.

---

## Tecnologias Utilizadas

O sistema foi construído utilizando a arquitetura Frontend consumindo serviços de Backend as a Service.

* **Frontend:**
    * **HTML5 & CSS3:** Estrutura e estilização.
    * **Bootstrap 5:** Responsividade, sistema de grid e componentes (Modais, Cards, Navbar).
    * **JavaScript (ES6+):** Lógica de negócio, manipulação do DOM e validações.
    * **SweetAlert2:** Biblioteca para alertas personalizados e interativos.
    * **ViaCEP API:** Preenchimento automático de endereço.

* **Backend & Banco de Dados:**
    * **Firebase Authentication:** Sistema de Login e Registro seguro.
    * **Cloud Firestore (NoSQL):** Banco de dados em tempo real para armazenar Clientes, Pets e Reservas.

## Arquitetura e Estrutura de Dados (Firebase)

O projeto utiliza uma abordagem **Serverless** com o **Google Firebase**, dividindo a responsabilidade do backend em dois pilares principais:

### 1. Autenticação (Firebase Authentication)
Responsável pela gestão de identidade e segurança.

### 2. Banco de Dados (Cloud Firestore)
Foi adotado um banco **NoSQL orientado a documentos** para garantir flexibilidade e performance em tempo real. A modelagem dos dados foi estruturada nas seguintes coleções:

* **`clientes`**
    * Armazena os dados cadastrais (Nome, Endereço, Contato).
    * *Chave de Busca:* E-mail do usuário (garantindo unicidade).

* **`pets`**
    * Contém os dados dos animais (Nome, Raça, Peso, Idade, Vacinas).
    * *Relacionamento:* Possui um campo `dono_email` que atua como uma chave estrangeira lógica, vinculando o pet ao seu tutor.

* **`reservas`**
    * Registra as solicitações de hospedagem, status (Pendente/Confirmado) e dados financeiros.
    * *Rastreabilidade:* Armazena o `transacao_id` e o histórico de alterações para auditoria do administrador.

---

## Funcionalidades

### Perfil Tutor (Cliente)
1.  **Cadastro Seguro:** Validação de senha forte (ISO 27001) e impedimento de caracteres inválidos no telefone.
2.  **Gestão de Pets:** Cadastro detalhado (Nome, Raça, Peso, Idade, Obs) e visualização em cards.
3.  **Reserva Inteligente:**
    * Seleção de Pet e Datas.
    * Escolha de Pacotes (Básico, Conforto, VIP).
    * **Simulação de Pagamento:** Validação de cartão de crédito (máscaras para número, validade e CVV) e geração de comprovante simulado.
4.  **Histórico:** Acompanhamento do status das reservas (Pendente, Confirmado, Concluído).

### Perfil Administrador
1.  **Dashboard de Métricas:** Visualização rápida de Faturamento, Check-ins/Check-outs do dia e Pendências.
2.  **Gestão de Reservas:**
    * Conferência de dados de pagamento (ID da Transação e Final do Cartão).
    * Aprovação ou Recusa de reservas com campo de observação.
3.  **Base de Clientes:** Listagem completa com pesquisa instantânea e acesso rápido ao WhatsApp do cliente.

---

## Diferenciais Técnicos

* **Máscaras de Input (RegEx):** Formatação automática enquanto o usuário digita para Telefone, CEP, Cartão de Crédito e Validade.
* **Tratamento de Erros:** O sistema impede o envio de formulários incompletos ou com dados inválidos antes mesmo de chegar ao servidor.
* **Feedback Visual:** Uso de loadings e confirmações animadas para todas as ações críticas (Salvar, Excluir, Reservar).

---

## Apresentação do Projeto

Link de apresentação no YOUTUBE
**[https://youtu.be/z0jsfgJRxrk]**

---
