# Modelos e Controladores

Esta página documenta as classes do modelo e controlador do sistema financeiro TUI, incluindo suas assinaturas, responsabilidades e diagramas.

## Classes do Modelo

### Transacao (br.org.zephyr.model)

A classe `Transacao` representa uma transação financeira no sistema, com validação de parâmetros para garantir integridade dos dados.

**Campos:**
- `UUID id` - Identificador único da transação
- `String descricao` - Descrição da transação
- `Double valor` - Valor monetário (deve ser positivo)
- `LocalDate createdAt` - Data de criação
- `TipoTransacao tipoTransacao` - Tipo da transação (enum)

**Localização:** `src/main/java/br/org/zephyr/model/Transacao.java`

```java
public class Transacao {
    private UUID id;
    private String descricao;
    private Double valor;
    private LocalDate createdAt;
    private TipoTransacao tipoTransacao;

    // Construtor com validação de parâmetros
    public Transacao(String descricao, Double valor, TipoTransacao tipoTransacao) {
        // Validação para garantir não-nulidade e valores positivos
        if (descricao == null || descricao.isEmpty()) {
            throw new IllegalArgumentException("Descrição não pode ser nula ou vazia");
        }
        if (valor == null || valor <= 0) {
            throw new IllegalArgumentException("Valor deve ser positivo");
        }
        if (tipoTransacao == null) {
            throw new IllegalArgumentException("Tipo de transação não pode ser nulo");
        }
        
        this.id = UUID.randomUUID();
        this.descricao = descricao;
        this.valor = valor;
        this.tipoTransacao = tipoTransacao;
        this.createdAt = LocalDate.now();
    }

    // Getters e Setters tradicionais
    public UUID getId() { return id; }
    public String getDescricao() { return descricao; }
    public void setDescricao(String descricao) { this.descricao = descricao; }
    public Double getValor() { return valor; }
    public void setValor(Double valor) { this.valor = valor; }
    public LocalDate getCreatedAt() { return createdAt; }
    public TipoTransacao getTipoTransacao() { return tipoTransacao; }
    public void setTipoTransacao(TipoTransacao tipoTransacao) { this.tipoTransacao = tipoTransacao; }
    
    @Override
    public String toString() {
        return String.format("Transacao{id=%s, descricao='%s', valor=%.2f, tipo=%s, data=%s}", 
                            id, descricao, valor, tipoTransacao, createdAt);
    }
}
```

### TipoTransacao (br.org.zephyr.model)

Enumeração que define os tipos de transação disponíveis no sistema.

**Valores:**
- `ENTRADA` - Receitas e valores que entram
- `SAIDA` - Despesas e valores que saem
- `INVESTIMENTO` - Aplicações e investimentos

**Localização:** `src/main/java/br/org/zephyr/model/TipoTransacao.java`

```java
public enum TipoTransacao {
    ENTRADA(1, "Entrada"),
    SAIDA(2, "Saída"),
    INVESTIMENTO(3, "Investimento");

    private final int codigo;
    private final String descricao;

    TipoTransacao(int codigo, String descricao) {
        this.codigo = codigo;
        this.descricao = descricao;
    }

    public int getCodigo() { return codigo; }
    public String getDescricao() { return descricao; }
    
    public static TipoTransacao fromCodigo(int codigo) {
        for (TipoTransacao tipo : values()) {
            if (tipo.codigo == codigo) {
                return tipo;
            }
        }
        throw new IllegalArgumentException("Código inválido: " + codigo);
    }
}
```

## Controlador

### TransacaoController (br.org.zephyr.controller)

Controlador responsável por gerenciar operações CRUD das transações. **Importante:** O armazenamento é feito em memória através de uma `List<Transacao>`, ou seja, os dados não são persistidos após o encerramento da aplicação.

**Responsabilidades:**
- Centralizar regras de negócio para CRUD de transações
- Gerenciar lista de transações em memória
- Validar operações antes de executá-las
- Fornecer métodos de busca e listagem

**Localização:** `src/main/java/br/org/zephyr/controller/TransacaoController.java`

```java
public class TransacaoController {
    private final List<Transacao> transacoes;

    public TransacaoController() {
        this.transacoes = new ArrayList<>();
    }

    /**
     * Cria uma nova transação e a adiciona à lista
     * @param descricao Descrição da transação
     * @param valor Valor da transação (deve ser positivo)
     * @param tipoTransacao Tipo da transação
     * @return A transação criada
     */
    public Transacao criarTransacao(String descricao, Double valor, TipoTransacao tipoTransacao) {
        Transacao transacao = new Transacao(descricao, valor, tipoTransacao);
        transacoes.add(transacao);
        return transacao;
    }

    /**
     * Lista todas as transações no console
     */
    public void listarTransacoes() {
        if (transacoes.isEmpty()) {
            System.out.println("Nenhuma transação encontrada.");
            return;
        }
        
        System.out.println("=== Lista de Transações ===");
        for (int i = 0; i < transacoes.size(); i++) {
            System.out.printf("%d. %s%n", i + 1, transacoes.get(i));
        }
    }

    /**
     * Adiciona uma transação já criada à lista
     * @param transacao Transação a ser adicionada
     */
    public void adicionarTransacao(Transacao transacao) {
        if (transacao != null) {
            transacoes.add(transacao);
        }
    }

    /**
     * Edita uma transação existente
     * @param id UUID da transação a ser editada
     * @param novaDescricao Nova descrição (opcional)
     * @param novoTipoTransacao Novo tipo (opcional)
     */
    public void editarTransacao(UUID id, String novaDescricao, TipoTransacao novoTipoTransacao) {
        Transacao transacao = buscarTransacao(id);
        if (transacao != null) {
            if (novaDescricao != null && !novaDescricao.isEmpty()) {
                transacao.setDescricao(novaDescricao);
            }
            if (novoTipoTransacao != null) {
                transacao.setTipoTransacao(novoTipoTransacao);
            }
            System.out.println("Transação editada com sucesso.");
        } else {
            System.out.println("Transação não encontrada.");
        }
    }

    /**
     * Exclui uma transação por índice
     * @param indice Índice da transação na lista (base 0)
     */
    public void excluirTransacao(int indice) {
        if (indice >= 0 && indice < transacoes.size()) {
            Transacao removida = transacoes.remove(indice);
            System.out.println("Transação removida: " + removida.getDescricao());
        } else {
            System.out.println("Índice inválido.");
        }
    }

    /**
     * Busca uma transação pelo UUID
     * @param id UUID da transação
     * @return Transação encontrada ou null
     */
    public Transacao buscarTransacao(UUID id) {
        return transacoes.stream()
                .filter(t -> t.getId().equals(id))
                .findFirst()
                .orElse(null);
    }

    /**
     * Retorna o número total de transações
     * @return Quantidade de transações
     */
    public int getTotalTransacoes() {
        return transacoes.size();
    }

    /**
     * Calcula o saldo total baseado nas transações
     * @return Saldo calculado
     */
    public Double calcularSaldo() {
        return transacoes.stream()
                .mapToDouble(t -> {
                    switch (t.getTipoTransacao()) {
                        case ENTRADA:
                            return t.getValor();
                        case SAIDA:
                            return -t.getValor();
                        case INVESTIMENTO:
                            return 0; // Neutro no saldo
                        default:
                            return 0;
                    }
                })
                .sum();
    }
}
```

## Exemplo de Uso

```java
public class ExemploUso {
    public static void main(String[] args) {
        TransacaoController controller = new TransacaoController();
        
        // Criando transações
        controller.criarTransacao("Salário", 3000.0, TipoTransacao.ENTRADA);
        controller.criarTransacao("Aluguel", 800.0, TipoTransacao.SAIDA);
        controller.criarTransacao("Aplicação CDB", 500.0, TipoTransacao.INVESTIMENTO);
        
        // Listando transações
        controller.listarTransacoes();
        
        // Calculando saldo
        Double saldo = controller.calcularSaldo();
        System.out.printf("Saldo atual: R$ %.2f%n", saldo);
    }
}
```

## Diagrama de Classes

```mermaid
classDiagram
    class Transacao {
        -UUID id
        -String descricao
        -Double valor
        -LocalDate createdAt
        -TipoTransacao tipoTransacao
        +Transacao(String, Double, TipoTransacao)
        +getId() UUID
        +getDescricao() String
        +setDescricao(String) void
        +getValor() Double
        +setValor(Double) void
        +getCreatedAt() LocalDate
        +getTipoTransacao() TipoTransacao
        +setTipoTransacao(TipoTransacao) void
        +toString() String
    }
    
    class TipoTransacao {
        <<enumeration>>
        +ENTRADA
        +SAIDA
        +INVESTIMENTO
        -int codigo
        -String descricao
        +getCodigo() int
        +getDescricao() String
        +fromCodigo(int) TipoTransacao
    }
    
    class TransacaoController {
        -List~Transacao~ transacoes
        +TransacaoController()
        +criarTransacao(String, Double, TipoTransacao) Transacao
        +listarTransacoes() void
        +adicionarTransacao(Transacao) void
        +editarTransacao(UUID, String, TipoTransacao) void
        +excluirTransacao(int) void
        +buscarTransacao(UUID) Transacao
        +getTotalTransacoes() int
        +calcularSaldo() Double
    }
    
    TransacaoController *-- Transacao : "gerencia 0..*"
    Transacao o-- TipoTransacao : "possui 1"
```

## Características Importantes

### Armazenamento em Memória
- **Atenção:** As transações são armazenadas em uma `List<Transacao>` em memória
- Os dados **não são persistidos** após o encerramento da aplicação
- Para persistência, seria necessário implementar camada de dados (banco de dados ou arquivos)

### Validações no Modelo
- A classe `Transacao` possui validação no construtor
- Garante que descrição não seja nula/vazia
- Garante que valor seja positivo
- Garante que tipo de transação seja válido

### Centralização no Controlador
- O `TransacaoController` centraliza todas as regras de negócio
- Fornece métodos para CRUD completo
- Inclui funcionalidades extras como cálculo de saldo
- Trata casos de erro (transação não encontrada, índices inválidos)

### Padrões de Design
- **Model-Controller**: Separação clara entre dados (Model) e lógica (Controller)
- **Enum para Tipos**: Uso de enumeração para garantir valores válidos
- **UUID para Identificação**: Identificadores únicos para transações
- **Validation**: Validação de entrada nos construtores e métodosWelcome to the tui-sistema-financeiro wiki!
