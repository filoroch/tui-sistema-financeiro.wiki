# Guia de Execução

## Pré-requisitos

- Java 17 ou superior
- Maven 3.6+
- Docker (opcional, para desenvolvimento com Dev Container)
- (Opcional) VS Code com a extensão Dev Containers

## Build e Execução com Maven

1. Clone o repositório:
   ```bash
   git clone https://github.com/filoroch/tui-sistema-financeiro.git
   cd tui-sistema-financeiro
   ```

2. Compile o projeto:
   ```bash
   mvn clean compile
   ```

3. Execute a aplicação:
   ```bash
   mvn exec:java -Dexec.mainClass="br.org.zephyr.view.App"
   ```
   (O ponto de entrada é a classe `br.org.zephyr.view.App`, que abrirá a interface TUI para gerenciar transações.)

## Execução via Dev Container (VS Code)

- Abra a pasta do projeto no VS Code.
- Certifique-se de ter Docker instalado e rodando.
- Com a extensão Dev Containers, pressione `Ctrl+Shift+P` e execute: "Dev Containers: Reopen in Container".
- O ambiente será provisionado automaticamente (Java, Maven, etc.).
- Use o terminal do container para executar os comandos Maven normalmente.

## Troubleshooting

- Caso haja erro de versão do Java, garanta que está usando Java 17+:
  ```bash
  java -version
  ```

- Se não conseguir executar via Maven, cheque se `pom.xml` está correto e se as dependências baixaram corretamente (`mvn clean install` pode ajudar).

- Para problemas com Dev Container, confira se o Docker está rodando e a extensão "Dev Containers" está instalada.

- Caso o menu do sistema TUI trave ou lance exceções, confira as validações de entrada (ex: UUIDs válidos ao editar transações).

- Para editar diagramas ou arquivos Markdown no GitHub, sempre confira se a sintaxe dos blocos Mermaid está correta (veja: https://docs.github.com/pt/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

## Dicas Extra

- O sistema usa arquitetura MVC: as transações são manipuladas através do menu textual, e todas as operações CRUD são realizadas em memória na versão atual.

- Para reconstruir ou ajustar diagramas e exemplos na wiki, consulte a documentação no README e os exemplos de Mermaid já usados no projeto.Welcome to the tui-sistema-financeiro wiki!
