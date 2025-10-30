# 💰 Sistema de Gestão de Fluxo de Caixa (CRUD Completo)

> **Projeto de Portfólio em Java** - Console Application com Persistência de Dados e POO.

## 🌟 Visão Geral e Funcionalidades
Este sistema simula o controle financeiro de um pequeno negócio ou portfólio pessoal. Permite o registro e o gerenciamento completo de receitas e despesas.

**Tecnologia:** Java (SE)

**Funcionalidades (CRUD):**
* **CREATE:** Registro de Receitas (visualizadas em **Verde**) e Despesas (visualizadas em **Vermelho**).
* **READ:** Exibição do Saldo Total e Listagem detalhada das transações em formato de tabela.
* **UPDATE:** Modificação da descrição e valor de transações existentes.
* **DELETE:** Exclusão de transações por ID.
* **Persistência:** Os dados são salvos automaticamente ao sair e carregados ao iniciar.

## 🧠 Destaque Conceitual: Programação Orientada a Objetos (POO)

Este projeto foi desenhado para demonstrar a aplicação prática dos pilares de POO e estruturas de dados essenciais em Java.

| Conceito Aplicado | Justificativa no Código |
| :--- | :--- |
| **Abstração & Polimorfismo** | A classe **`Transacao`** é `abstract` e define um contrato comum (método `calcularValor()`). `Receita` e `Despesa` implementam esse método de forma polimórfica, garantindo que o saldo seja calculado corretamente (adição vs. subtração). |
| **Herança** | `Receita` e `Despesa` estendem `Transacao`, herdando atributos comuns (`id`, `valorBase`, `descricao`), o que promove a reutilização de código e um design de classes limpo. |
| **Estrutura de Dados** | Utilização de um **`HashMap<Integer, Transacao>`** para armazenar as transações. Isso garante que a busca, deleção e atualização por ID sejam executadas em tempo constante **O(1)**, otimizando a performance. |
| **Persistência** | Implementação da interface **`Serializable`** e uso de `ObjectOutputStream`/`ObjectInputStream` para salvar o estado completo do `HashMap` em um arquivo binário (`transacoes.dat`) entre as sessões. |
| **Robustez** | Tratamento de exceções com **`try-catch`** em todas as interações de entrada do usuário (`Scanner`) para impedir que o programa trave (`crash`) por erro de formato de dado. |

## 🚀 Como Rodar o Projeto

1.  **Clone o repositório:** `git clone [COLOQUE SEU LINK DO REPOSITÓRIO AQUI]`
2.  **Compile:** Navegue até a pasta `src/` e compile todos os arquivos: `javac *.java`
3.  **Compile:** (Atenção: Garanta que o terminal esteja na pasta src) Use o curinga para compilar todas as classes de uma vez: javac *.java

---

**Lembre-se de clicar em "Commit changes" no final da página de edição do GitHub para salvar.** Seu portfólio estará finalizado!

