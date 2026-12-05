# Instalação experimental no WSL2

Pré-requisitos: Git, acesso autorizado ao repositório privado e Hermes Agent instalado conforme https://hermes-agent.nousresearch.com/docs/getting-started/quickstart . Se não estiver instalado, consulte a documentação oficial, apresente o comando ao usuário e obtenha autorização antes de instalar. Não reutilize tokens copiados de chats, nem exponha segredos.

1. Clone em uma pasta exclusiva, fora do laboratório anterior. Se não houver acesso Git autenticado, peça ao usuário um ZIP baixado pelo GitHub ou autenticação via mecanismo oficial. Não torne o repositório público automaticamente.
2. Na raiz deste clone, confirme a versão e os perfis existentes:
```bash
hermes --version
hermes profile list
hermes profile install --help
```
3. Se algum dos três nomes abaixo já existir, PARE: não sobrescreva, apague ou faça atualização automática. Se os comandos não estiverem disponíveis, reporte a incompatibilidade.
```bash
hermes profile install ./profiles/lab-pedagogico
hermes profile install ./profiles/lab-acessibilidade
hermes profile install ./profiles/lab-orquestrador
hermes profile list
```
4. Configure cada modelo e autenticação com a interface oficial do Hermes. Consulte `hermes -p NOME setup --help` e `hermes -p NOME model --help`. Escolha modelos disponíveis na conta do usuário; para uma comparação inicial, prefira o mesmo modelo nos três perfis se disponível. Não suponha que o login OpenCode seja automaticamente reutilizável. Registre apenas fornecedor e identificador de modelo, nunca tokens.
5. No perfil orquestrador, confira se o plugin oficial advanced-delegation está disponível e habilitado, usando a documentação de plugins/delegação da versão instalada. Não instale plugins de terceiros. Execute `hermes -p lab-orquestrador delegation config` para verificar/configurar o backend profile_routes e os dois perfis listados no config distribuído. Se o comando não existir ou o backend estiver indisponível, reporte e consulte a documentação oficial, sem trocar silenciosamente para o backend default.
6. Abra `hermes -p lab-orquestrador chat` e execute o roteiro [H01](tests/smoke-test.md). Não simule delegações. Não execute os perfis simultaneamente com outras sessões que compartilhem o mesmo estado.

Perfis separam estado, não são uma barreira de segurança do SO. Não conceda acesso a dados pessoais, Drive, agenda ou serviços externos nesta etapa. Não altere perfis anteriores. Não use atualização de distribuição sobre skills aprimoradas sem backup e revisão.

Referências oficiais:
- https://hermes-agent.nousresearch.com/docs/user-guide/profiles
- https://hermes-agent.nousresearch.com/docs/user-guide/profile-distributions
- https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation
