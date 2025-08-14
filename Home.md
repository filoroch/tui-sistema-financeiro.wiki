# Sistema Financeiro TUI

## Visão Geral

O Sistema Financeiro TUI é uma aplicação de terminal interativa desenvolvida em Java que implementa um sistema de gerenciamento de transações financeiras. O projeto utiliza uma Interface de Usuário Textual (TUI) para proporcionar uma experiência de linha de comando intuitiva e eficiente.

O sistema permite aos usuários realizar operações CRUD (Create, Read, Update, Delete) em transações financeiras, categorizadas em três tipos: ENTRADA, SAÍDA e INVESTIMENTO. Todas as transações são armazenadas em memória durante a execução da aplicação.

## Arquitetura (MVC)

O projeto segue rigorosamente o padrão arquitetural **Model-View-Controller (MVC)**, garantindo separação clara de responsabilidades:

- **Model**: Responsável pela representação dos dados e lógica de negócio
  - `Transacao.java`: Entidade principal que representa uma transação financeira
  - `TipoTransacao.java`: Enumeração que define os tipos de transação

- **View**: Camada de apresentação e interface com o usuário
  - `App.java`: Interface de terminal que apresenta menus interativos

- **Controller**: Mediador entre Model e View, gerencia a lógica de aplicação
  - `TransacaoController.java`: Controlador que gerencia operações sobre transações

## Estrutura do Projeto

```
src/
└── main/
    └── java/
        └── br/
            └── org/
                └── zephyr/
                    ├── model/
                    │   ├── Transacao.java
                    │   └── TipoTransacao.java
                    ├── controller/
                    │   └── TransacaoController.java
                    └── view/
                        └── App.java
```

### Descrição dos Componentes

- **`Transacao.java`**: Modelo de dados com campos:
  - `UUID id`: Identificador único
  - `String descricao`: Descrição da transação
  - `Double valor`: Valor monetário
  - `LocalDate createdAt`: Data de criação
  - `TipoTransacao tipoTransacao`: Tipo da transação

- **`TipoTransacao.java`**: Enum com valores:
  - `ENTRADA`: Receitas/ganhos
  - `SAIDA`: Despesas/gastos
  - `INVESTIMENTO`: Aplicações financeiras

- **`TransacaoController.java`**: Controlador com métodos:
  - `criarTransacao()`: Cria nova transação
  - `listarTransacoes()`: Lista todas as transações
  - `adicionarTransacao()`: Adiciona transação à lista
  - `editarTransacao()`: Edita transação existente
  - `excluirTransacao()`: Remove transação
  - `buscarTransacao()`: Busca por ID

## Como Executar

### Pré-requisitos
- Java 17 ou superior
- Apache Maven

### Executando o Projeto

1. Clone o repositório:
```bash
git clone https://github.com/filoroch/tui-sistema-financeiro.git
cd tui-sistema-financeiro
```

2. Compile e execute:
```bash
mvn clean compile exec:java -Dexec.mainClass=br.org.zephyr.view.App
```

3. Interaja com o menu principal:
   - **1**: Visualizar transações
   - **2**: Adicionar nova transação
   - **3**: Editar transação existente
   - **0**: Sair da aplicação

## Diagrama de Classes (Mermaid)

```mermaid
classDiagram
namespace br.org.zephyr.model {
  class Transacao
  class TipoTransacao
}
namespace br.org.zephyr.controller {
  class TransacaoController
}
namespace br.org.zephyr.view {
  class App
}
class Transacao{
  +UUID id
  +String descricao
  +Double valor
  +LocalDate createdAt
  +TipoTransacao tipoTransacao
}
class TipoTransacao{
  <<enumeration>>
  ENTRADA
  SAIDA
  INVESTIMENTO
}
class TransacaoController{
  +List<Transacao> transacoes
  +criarTransacao(String, Double, TipoTransacao) Transacao
  +listarTransacoes() void
  +adicionarTransacao(Transacao) void
  +editarTransacao(UUID, String, TipoTransacao) void
  +excluirTransacao(int) void
  +buscarTransacao(UUID) Transacao
}
class App{
  +main(String[]) void
}
App --> TransacaoController : usa
TransacaoController *-- Transacao : gerencia
Transacao o-- TipoTransacao : tipo
```

## Fluxo Básico (Mermaid)

```mermaid
flowchart TD
    Start([Início: Usuário inicia App])
    Menu{Menu Principal}
    Visualizar[Visualizar transações]
    Adicionar[Adicionar nova transação]
    Editar[Editar transação]
    Sair([Sair])
    
    Start --> Menu
    Menu -->|1| Visualizar
    Menu -->|2| Adicionar
    Menu -->|3| Editar
    Menu -->|0| Sair
    
    Visualizar --> Menu
    Adicionar --> Menu
    Editar --> Menu
```

## Roadmap

### Versão Atual (v1.0)
- ✅ Implementação básica do padrão MVC
- ✅ CRUD completo de transações em memória
- ✅ Interface TUI interativa
- ✅ Categorização por tipos de transação

### Próximas Funcionalidades

#### v1.1 - Persistência
- 🔄 Implementar persistência em arquivo (JSON/CSV)
- 🔄 Carregamento automático de dados na inicialização
- 🔄 Backup automático das transações

#### v1.2 - Relatórios
- 📋 Relatórios financeiros por período
- 📊 Estatísticas de gastos por categoria
- 💰 Cálculo de saldo total
- 📈 Gráficos de tendências (ASCII art)

#### v1.3 - Funcionalidades Avançadas
- 🔍 Sistema de busca avançada
- 🏷️ Tags personalizadas para transações
- 📅 Filtros por data e valor
- 💼 Múltiplas contas/carteiras

#### v2.0 - Interface Gráfica
- 🖥️ Migração para JavaFX
- 🎨 Interface gráfica moderna
- 📱 Responsividade
- 🔐 Sistema de autenticação

### Contribuições

Contribuições são bem-vindas! Por favor:
1. Faça um fork do projeto
2. Crie uma branch para sua feature
3. Commit suas mudanças
4. Abra um Pull Request

---

**Desenvolvido com ❤️ usando Java e padrão MVC**Welcome to the tui-sistema-financeiro wiki!
