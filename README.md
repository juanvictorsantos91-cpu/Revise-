# Revise

Plataforma educacional independente em planejamento e desenvolvimento.

Esta branch contém a documentação de fundação do produto. Para consultar os requisitos, decisões e plano técnico, comece pelo [Índice da documentação](INDICE_DOCUMENTACAO.md).

## Documentação do projeto
- [Documento Mestre](DOCUMENTO_MESTRE.md)
- [Roadmap](ROADMAP.md)
- [Arquitetura Técnica](ARQUITETURA.md)
- [Diretrizes Visuais](DIRETRIZES_VISUAIS.md)
- [Registro de Decisões](REGISTRO_DE_DECISOES.md)

## Estado atual do código
A auditoria inicial identificou uma tela de login responsiva em index.html. Ela representa a interface visual inicial, mas não realiza autenticação real. Backend, banco de dados, integração OAuth e módulos educacionais ainda não foram implementados no código auditado.

## Direção técnica atual
- Preferência de backend e banco: Supabase / PostgreSQL.
- Prioridade: equilíbrio entre custo, simplicidade, segurança e crescimento.
- React + TypeScript + Vite são a stack de frontend recomendada, ainda sujeita à validação.
- A contratação e configuração da infraestrutura de produção ficam para uma das últimas etapas.
- Não há serviço de produção declarado como contratado ou configurado.

## Executar a tela de login atual
Abra index.html no navegador. A imagem de fundo depende de conexão com a internet.

## Importante
Esta branch é documental e está separada da main. Os itens descritos nos documentos são requisitos, decisões ou propostas; não devem ser tratados como funcionalidades implementadas ou testadas sem evidência no código.
