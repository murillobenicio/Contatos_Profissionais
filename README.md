# Egg Social

Cartão de apresentação mobile desenvolvido na Etec Professor Milton Gazzetti. Reúne uma apresentação pessoal e atalhos para canais de contato.

## Funcionalidades

- Apresentação do autor em uma tela de perfil.
- Navegação por abas entre apresentação e contatos.
- Abertura de canais externos, como LinkedIn, e-mail e telefone, pelo aplicativo correspondente.

## Tecnologias

TypeScript, React Native, Expo SDK 51 e Expo Router.

## Compatibilidade

**🟡 Depende de cliente compatível.** Expo SDK 51 (`~51.0.10` no manifesto e `51.0.10` no lockfile), React Native `0.74.1`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=18`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

O app usa Expo Router e `@expo/html-elements`. Os links `tel:` e `mailto:` dependem de aplicativos disponíveis no dispositivo. O manifesto também configura Metro para web.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Contatos_Profissionais.git
cd Contatos_Profissionais
npm ci --legacy-peer-deps
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 51 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Teste as duas abas e um link HTTPS. Em um aparelho físico, confirme que telefone e e-mail abrem os aplicativos corretos. A versão web pode ser testada com `npx expo start --web`.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
