# Sistema de Gerenciamento de Loja

Este repositório contém o Trabalho Prático (TP) focado na demonstração de como o desenvolvimento orientado a testes auxilia na manutenção e confiabilidade de sistemas de software.

## 1. Membros do Grupo
*   **Léo Soares de Oliveira Júnior**
*   **Matheus Guimarães Couto de Melo Afonso**

## 2. Explicação do Sistema
Aplicação web minimalista para gestão de vendas e estoque. O sistema permite que pequenos lojistas gerenciem seu fluxo de produtos de forma direta através do navegador.

### Funcionalidades Planejadas:
*   **Interface de Venda:** Campo para inserir o nome do produto e a quantidade vendida.
*   **Atualização de Estoque:** Dedução automática dos itens vendidos de uma base de dados local.
*   **Histórico de Transações:** Exibição das últimas vendas realizadas na sessão.

### O Papel dos Testes na Manutenção
O objetivo central deste projeto é mostrar que, mesmo em sistemas simples, os testes garantem que alterações futuras (como mudar a forma de cálculo de impostos ou aplicar descontos) não corrompam as regras de negócio existentes. A suite de testes validará se o sistema impede vendas de produtos inexistentes ou com estoque insuficiente.

## 3. Tecnologias Utilizadas
A escolha tecnológica priorizou a simplicidade e a ausência de dependências complexas (Vanilla Web Stack):

*   **HTML5:** Estruturação semântica da interface do usuário.
*   **CSS3:** Estilização básica e layout responsivo.
*   **JavaScript (ES6+):** Lógica de manipulação de DOM, gerenciamento de estado em memória e regras de negócio.
*   **Jest:** Framework utilizado para os testes unitários da lógica de estoque, garantindo a integridade do sistema durante o processo de manutenção.