# Revise — tela de acesso

Primeira implementação da tela de login responsiva do Revise.

## O que está incluído
- Layout mobile-first em tela cheia, com arte de fundo e degradê escuro.
- Ações principais para Apple e Google.
- Acesso por e-mail em modal, sem formulário exposto na tela inicial.
- Atalho para biometria/Passkey.
- Selo dinâmico de último método usado (armazenado localmente quando a autenticação for integrada).
- Estados acessíveis para mensagens e modal, foco visível e suporte a movimento reduzido.

## Estado da autenticação
Esta entrega implementa a interface e as interações de apresentação. **Ainda não autentica usuários nem envia OTP/magic link**: o repositório estava vazio e não contém backend, chaves OAuth, URLs de callback ou serviço de autenticação. Os botões informam isso de forma clara, sem simular um login bem-sucedido.

## Próxima integração
Conectar um provedor de autenticação (por exemplo, Supabase ou Firebase), configurar OAuth Apple/Google, e-mail OTP e WebAuthn/Passkeys. Depois, persistir o último método de login somente após uma autenticação confirmada. Substituir também os links temporários de Termos e Privacidade pelas páginas oficiais do projeto.

## Executar localmente
Abra `index.html` no navegador. A imagem de fundo é carregada de Unsplash e requer internet.
