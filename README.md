# Revise

Interface inicial de acesso do Revise, construída em HTML, CSS e JavaScript puro. A experiência é responsiva e apresenta opções de entrada com Apple, Google, e-mail e Passkey.

> **Importante:** esta versão é somente a interface. A autenticação ainda não está conectada: os botões exibem mensagens informativas, e nenhum login, envio de link/OTP ou cadastro é realizado.

## Funcionalidades da interface

- Layout responsivo com abordagem mobile-first.
- Opções visuais de acesso com Apple, Google, e-mail e biometria/Passkey.
- Modal de e-mail com validação do campo.
- Indicação local do último método de acesso selecionado, preparada para uma futura integração.
- Estados acessíveis para mensagens e modal, foco visível e suporte à preferência por movimento reduzido.

## Executar localmente

Abra `index.html` diretamente em um navegador. A imagem de fundo é carregada do Unsplash, portanto requer conexão com a internet.

## Próxima etapa: autenticação

Para permitir acesso real, será necessário integrar um provedor de autenticação e configurar as credenciais e URLs de retorno apropriadas. A integração poderá incluir:

- OAuth com Apple e Google;
- autenticação por e-mail (OTP ou magic link);
- WebAuthn/Passkeys;
- armazenamento seguro da sessão e tratamento de erros.

Nenhuma credencial ou configuração de backend está incluída neste repositório. Não coloque segredos de autenticação no código do navegador; use as variáveis de ambiente e as configurações seguras recomendadas pelo provedor escolhido.

## Estado do projeto

Este repositório contém a primeira implementação da tela de acesso e suas interações de apresentação. A autenticação real e o backend ainda precisam ser implementados.
