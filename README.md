# Hermes Multiagent Lab · 0.1.0

Experimento isolado de infraestrutura para Educação Profissional e Tecnológica (EPT). Não altera a arquitetura conceitual nem o laboratório OpenCode anterior (`lufemendes/multiagent-lab`, referência inicial `585cbcce111ee431ba4cc2ddb4a284b61608e181`).

## Hipótese
Hermes Agent executa três perfis independentes: orquestrador, pedagógico e acessibilidade. OpenCode pode auxiliar na instalação, mas não é o motor da delegação Hermes. Modelos são escolhidos localmente por perfil.

- [Instalação](INSTALL.md)
- [Arquitetura e governança](architecture/orchestration.md)
- [Teste de delegação](tests/smoke-test.md)
- [Teste de memória e refinamento](tests/memory-test.md)
- [Alternativa Kanban](tests/kanban-test.md)
- [Registro de resultados](tests/results-template.md)

**Estado:** distribuição experimental preparada; execução e persistência ainda não validadas. Não há API própria, serviço hospedado ou credenciais distribuídas. Repositório privado; licença de distribuição a definir antes da abertura.
