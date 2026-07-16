☕ Trilha Java Básico & POO: Sistema Bancário Simples
Este repositório contém a implementação de um sistema bancário simplificado desenvolvido em Java para consolidar conceitos fundamentais de Programação Orientada a Objetos (POO). O sistema simula operações bancárias reais em contas correntes e poupanças, integrando regras de negócio e controle de data/hora para cada transação.

🎯 Objetivos de Aprendizado
Abstração & Encapsulamento: Proteção de dados sensíveis (saldos, limites) usando modificadores de acesso privados, getters e setters.

Herança & Polimorfismo: Criação de uma classe base Conta herdada por ContaCorrente e ContaPoupanca, sobrescrevendo comportamentos específicos de saque e rendimento.

Manipulação de Data e Hora: Registro exato do momento de realização de cada transação utilizando a API moderna do Java (java.time).

🛠️ Funcionalidades do Sistema
O sistema simula um terminal bancário com as seguintes operações:

Depósito: Incrementa o saldo da conta e registra a data/hora da ação.

Saque:

Conta Corrente: Permite a utilização de um limite de cheque especial configurado.

Conta Poupança: Permite saques apenas dentro do saldo disponível.

Transferência: Envia valores entre contas (ex: Corrente para Poupança) atualizando ambos os saldos e registrando o histórico.

Configuração & Registro Temporal: Todas as operações geram um comprovante detalhado exibindo o tipo da transação, valor envolvido e o carimbo de data e hora formatado.
