# Protocolo de orquestração

O usuário conversa com lab-orquestrador. Ele interpreta a demanda, seleciona especialistas conforme necessidade, delega usando recursos nativos e integra resultados. Para o teste inicial, pedagógico elabora e acessibilidade revisa; a revisão recebe a proposta real. Nenhuma comunicação direta entre especialistas.

Perfis: identidade SOUL.md, modelo escolhido pelo usuário, skills próprias, estado persistente local. Não compartilhar memórias nem expor credenciais. A separação de perfis não é sandbox de segurança. Inicialmente use apenas dados fictícios e ferramentas necessárias.

A delegação profile_routes permite selecionar identidade/modelo por tarefa, mas o mecanismo de subagentes restringe a ferramenta memory. Portanto, testar separadamente comunicação, recuperação de memória e persistência originada de trabalho delegado. Não contornar restrições escrevendo arquivos de memória manualmente. Se insuficiente, testar execução persistente por Kanban, sem desenvolver APIs.

## Retroalimentação
- Especialistas propõem aprendizados limitados a sua função, com evidência e feedback.
- Orquestrador registra apenas lições de coordenação, seleção, dependências e integração.
- Memória operacional distingue fatos confirmados, preferências autorizadas e hipóteses; não guarda dados identificáveis de estudantes.
- Alterações de skills: apresentar proposta/diff, proveniência, justificativa, testes e risco; aguardar aval humano nesta fase. Não alterar competências centrais.
- Curadoria futura: pesquisar repositórios públicos usando busca/API oficial quando possível. Licença ausente não equivale a autorização. Registrar URL, versão/commit, licença, compatibilidade, dependências e riscos de execução/injeção de instruções. Avaliar em ambiente isolado; orquestrador recomenda; usuário aprova antes de instalação. Nenhuma instalação automática de skills externas nesta versão.

## Evidência
Registrar chamadas nativas, identificador observável, rota, modelo efetivo quando disponível, status, duração observável e decisões de integração. Nunca inventar valores. Falhas e fallback devem ficar explícitos.
