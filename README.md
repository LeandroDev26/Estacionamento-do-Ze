# 🚗 Estacionamento "Seu Zé" (Stack Implementation)

Projeto de Estrutura de Dados que simula um estacionamento em formato de corredor (Pilha), onde o último carro a entrar deve ser o primeiro a sair.

## 🛠️ Funcionalidades
* **Ocupar Vaga:** Adiciona um veículo ao topo da pilha (entrada SUL).
* **Desocupar Vaga:** Remove um veículo específico, movendo temporariamente os outros e contabilizando o número de deslocamentos realizados.
* **Visualização:** Desenho do estacionamento via console mostrando as vagas ocupadas.

## 💻 Aspectos Técnicos
* **Estrutura de Dados:** Implementação de Pilha (LIFO) usando `struct` e `arrays`.
* **Manipulação de Strings:** Uso de `string.h` para gerenciar placas de veículos.