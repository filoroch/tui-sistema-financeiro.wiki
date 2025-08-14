# Contribuição

## Como contribuir

1. Faça um fork do repositório para sua conta no GitHub.
2. Crie uma branch exclusiva para sua feature/correção:
   ```
   git checkout -b feature/NomeDaFeature
   ```
3. Implemente suas alterações seguindo as seções abaixo de convenção de código e boas práticas.
4. Faça commits pequenos e frequentes, seguindo o padrão de mensagens.
5. Envie sua branch com:
   ```
   git push origin feature/NomeDaFeature
   ```
6. Abra um Pull Request (PR) para a branch `main`, detalhando o que foi feito.
7. Aguarde revisão. Faça ajustes, se necessário.

## Padrão de Commits

Adote o padrão "tipo: descrição", por exemplo:
- `feat: adiciona importação de CSV`
- `fix: corrige validação de valor em Transacao`
- `docs: atualiza README e adiciona diagrama de classes`
- `refactor: melhora lógica do menu principal`
- `test: adiciona testes para TransacaoController`

Tipos comuns:
- feat – nova funcionalidade
- fix – correção de bug
- docs – documentação
- refactor – refatoração sem alteração de funcionalidade
- test – testes
- chore – tarefas básicas e manutenção

## Convenções de Código

- Siga o padrão Java: nomes de classes em PascalCase, métodos/variáveis em camelCase.
- Organização em pacotes conforme arquitetura MVC: 
  - `br.org.zephyr.model` – entidades e enums
  - `br.org.zephyr.controller` – lógica de negócio (ex: TransacaoController)
  - `br.org.zephyr.view` – interação com usuário (App)
- Documente métodos e classes principais com Javadoc.
- Execute testes antes de enviar PRs.
- Use validações adequadas (ex: equals para UUID, checagem de nulidade).

## Checklist para PR

- [ ] O código está rodando localmente sem erros?
- [ ] Os testes foram executados com sucesso?
- [ ] Não há quebras de padrão de commit?
- [ ] O README/diagrama/documentação precisam ser atualizados?
- [ ] Breve descrição do que foi feito no corpo do PR.
- [ ] Não há arquivos desnecessários (personal configs, etc).

## Dicas

- Consulte o [README.md](../blob/main/README.md) para arquitetura, fluxo e detalhes da estrutura do projeto.
- Contribuições de melhorias na documentação, exemplos de uso e fluxos de diagramas são bem-vindas.
- Antes de grandes alterações, abra uma issue para discussão.

**Obrigado por contribuir!**Welcome to the tui-sistema-financeiro wiki!
