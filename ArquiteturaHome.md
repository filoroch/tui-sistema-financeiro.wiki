# Arquitetura do Sistema Financeiro TUI

Este documento descreve a arquitetura do sistema financeiro baseado no padrão **Model-View-Controller (MVC)**, detalhando as responsabilidades de cada camada, decisões arquiteturais e pontos de melhoria identificados.

## 📁 Estrutura das Camadas

### Model (Modelo)
Responsável pela lógica de negócio e manipulação de dados.

**Responsabilidades:**
- Gerenciamento de dados financeiros (contas, transações, categorias)
- Validação de regras de negócio
- Persistência e recuperação de dados
- Cálculos financeiros (saldos, totais, estatísticas)

**Componentes principais:**
- `Account`: Gerencia contas bancárias
- `Transaction`: Manipula transações financeiras
- `Category`: Organiza categorias de gastos
- `Budget`: Controla orçamentos e metas

### View (Visão)
Responsável pela interface do usuário e apresentação dos dados.

**Responsabilidades:**
- Renderização da interface TUI (Terminal User Interface)
- Formatação e exibição de dados financeiros
- Captura de entrada do usuário
- Feedback visual e mensagens de status

**Componentes principais:**
- `MainView`: Tela principal do sistema
- `TransactionView`: Interface para gerenciar transações
- `AccountView`: Interface para contas
- `ReportView`: Visualização de relatórios

### Controller (Controlador)
Responsável pela coordenação entre Model e View.

**Responsabilidades:**
- Processamento de comandos do usuário
- Coordenação entre Model e View
- Navegação entre telas
- Tratamento de eventos e ações

**Componentes principais:**
- `MainController`: Controlador principal
- `TransactionController`: Gerencia ações de transações
- `AccountController`: Controla operações de contas
- `ReportController`: Coordena geração de relatórios

## ⚙️ Decisões Arquiteturais

### Armazenamento em Memória
**Decisão:** Utilizar armazenamento em memória para dados durante a execução.

**Justificativa:**
- Simplicidade de implementação inicial
- Performance otimizada para operações frequentes
- Menor complexidade de setup e configuração
- Adequado para prototipagem e desenvolvimento inicial

**Implicações:**
- Dados perdidos ao encerrar a aplicação
- Limitação de capacidade baseada na RAM disponível
- Necessidade futura de implementar persistência

### Arquitetura MVC
**Decisão:** Implementar o padrão Model-View-Controller.

**Justificativa:**
- Separação clara de responsabilidades
- Facilita manutenção e testing
- Permite desenvolvimento paralelo das camadas
- Padrão bem estabelecido e documentado

## 🔧 Pontos de Melhoria Identificados

### 1. Implementação de equals() para UUIDs
**Problema:** Comparação inadequada de objetos que utilizam UUID como identificador.

**Impacto:**
- Possível inconsistência na identificação de objetos
- Problemas em operações de busca e comparação
- Comportamento imprevisível em coleções (Set, Map)

**Solução Recomendada:**
```java
@Override
public boolean equals(Object obj) {
    if (this == obj) return true;
    if (obj == null || getClass() != obj.getClass()) return false;
    
    EntityWithUUID that = (EntityWithUUID) obj;
    return Objects.equals(this.uuid, that.uuid);
}

@Override
public int hashCode() {
    return Objects.hash(uuid);
}
```

### 2. Persistência de Dados
**Problema:** Dados perdidos a cada reinicialização.

**Soluções Propostas:**
- Implementar serialização JSON/XML
- Integração com banco de dados (H2, SQLite)
- Sistema de backup automático

### 3. Tratamento de Erros
**Problema:** Tratamento inconsistente de exceções.

**Melhorias:**
- Implementar hierarquia de exceções customizadas
- Logging estruturado de erros
- Recuperação graceful de falhas

### 4. Validação de Entrada
**Problema:** Validação limitada de dados de entrada.

**Melhorias:**
- Implementar validadores robustos
- Sanitização de entrada do usuário
- Feedback detalhado de erros de validação

## 💻 Exemplos de Código

### Exemplo: Model - Classe Account
```java
public class Account {
    private UUID id;
    private String name;
    private BigDecimal balance;
    private AccountType type;
    
    public Account(String name, AccountType type) {
        this.id = UUID.randomUUID();
        this.name = name;
        this.type = type;
        this.balance = BigDecimal.ZERO;
    }
    
    public void deposit(BigDecimal amount) {
        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        this.balance = this.balance.add(amount);
    }
    
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        
        Account account = (Account) obj;
        return Objects.equals(this.id, account.id);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

### Exemplo: View - Interface TUI
```java
public class AccountView {
    private Scanner scanner;
    
    public AccountView() {
        this.scanner = new Scanner(System.in);
    }
    
    public void displayAccounts(List<Account> accounts) {
        System.out.println("\n=== CONTAS ===");
        System.out.println("+" + "-".repeat(60) + "+");
        System.out.printf("| %-20s | %-15s | %-15s |%n", 
                         "Nome", "Tipo", "Saldo");
        System.out.println("+" + "-".repeat(60) + "+");
        
        for (Account account : accounts) {
            System.out.printf("| %-20s | %-15s | R$ %10.2f |%n",
                             account.getName(),
                             account.getType(),
                             account.getBalance());
        }
        System.out.println("+" + "-".repeat(60) + "+");
    }
    
    public String getAccountName() {
        System.out.print("Nome da conta: ");
        return scanner.nextLine().trim();
    }
}
```

### Exemplo: Controller - Coordenação
```java
public class AccountController {
    private AccountService accountService;
    private AccountView accountView;
    
    public AccountController(AccountService service, AccountView view) {
        this.accountService = service;
        this.accountView = view;
    }
    
    public void listAccounts() {
        try {
            List<Account> accounts = accountService.getAllAccounts();
            accountView.displayAccounts(accounts);
        } catch (Exception e) {
            System.err.println("Erro ao listar contas: " + e.getMessage());
        }
    }
    
    public void createAccount() {
        try {
            String name = accountView.getAccountName();
            AccountType type = accountView.getAccountType();
            
            Account newAccount = accountService.createAccount(name, type);
            System.out.println("Conta criada com sucesso: " + newAccount.getName());
        } catch (Exception e) {
            System.err.println("Erro ao criar conta: " + e.getMessage());
        }
    }
}
```

### Exemplo: Service Layer - Lógica de Negócio
```java
public class AccountService {
    private Map<UUID, Account> accounts;
    
    public AccountService() {
        this.accounts = new HashMap<>();
    }
    
    public Account createAccount(String name, AccountType type) {
        validateAccountName(name);
        
        Account account = new Account(name, type);
        accounts.put(account.getId(), account);
        return account;
    }
    
    public List<Account> getAllAccounts() {
        return new ArrayList<>(accounts.values());
    }
    
    public Optional<Account> findById(UUID id) {
        return Optional.ofNullable(accounts.get(id));
    }
    
    private void validateAccountName(String name) {
        if (name == null || name.trim().isEmpty()) {
            throw new IllegalArgumentException("Nome da conta não pode estar vazio");
        }
        
        if (name.length() > 50) {
            throw new IllegalArgumentException("Nome da conta muito longo (máx. 50 caracteres)");
        }
    }
}
```

## 🚀 Próximos Passos

1. **Implementar correção de equals/hashCode** em todas as entidades
2. **Desenvolver sistema de persistência** (JSON/Database)
3. **Melhorar tratamento de exceções** com logging
4. **Implementar testes unitários** para cada camada
5. **Adicionar validação robusta** de entrada de dados
6. **Criar documentação de API** interna
7. **Implementar sistema de backup** automático

## 📚 Referências

- [Padrão MVC - Oracle](https://www.oracle.com/java/technologies/model-view-controller.html)
- [UUID Best Practices](https://docs.oracle.com/javase/8/docs/api/java/util/UUID.html)
- [Effective Java - Joshua Bloch](https://www.oreilly.com/library/view/effective-java/9780134686097/)
- [Clean Architecture - Robert Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)Welcome to the tui-sistema-financeiro wiki!
