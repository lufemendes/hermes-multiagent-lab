# H05 — Alternativa de execução persistente (segunda etapa)

Somente após H01–H04, se necessário. Documentação oficial: https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban

Crie quadro exclusivo (sem alterar quadro ativo existente):
```bash
hermes kanban boards create hermes-ept-lab --name "Hermes EPT Lab"
hermes kanban --board hermes-ept-lab list
```

Leia a ajuda da versão instalada para disponibilizar ferramentas do quadro ao orquestrador. O orquestrador cria tarefa de planejamento atribuída a lab-pedagogico, depois tarefa de revisão atribuída a lab-acessibilidade, dependente da primeira. Cada worker deve completar sua própria tarefa; orquestrador integra resultados. Use dispatcher nativo, inicialmente `hermes kanban --board hermes-ept-lab dispatch --dry-run` para inspecionar, depois dispatch sem dry-run somente com autorização de execução; consulte docs sobre conclusão e dependências. Não habilite gateways, cron ou serviços permanentes automaticamente. Registre IDs de tarefas, perfis, dependências, logs e estados.

Repita H03/H04 para verificar se a execução por worker efetivamente recupera e grava memória individual. Não assumir persistência apenas pela existência de um perfil. Comparar com profile_routes em custo, tempo, rastreabilidade, instalação e complexidade. Nenhuma API própria.
