# Solidarize Glass — Etapa 01 (tema e login)

## O que foi implementado

- `lib/theme/solidarize_colors.dart`: tokens de cor e gradiente do Solidarize Glass.
- `lib/theme/solidarize_theme.dart`: temas Material 3 claro e escuro, com campos,
  botoes e caixas de selecao padronizados.
- `lib/widgets/solidarize_background.dart`: fundo com gradientes radiais de baixo custo.
- `lib/widgets/solidarize_glass.dart`: componente reutilizavel `SolidarizeGlass`
  usando `LiquidGlassLens` e `LiquidGlassStyle` da biblioteca 5.2.0; Lite Glass
  por padrao e refracao verdadeira como opcao.
- `lib/widgets/solidarize_primary_button.dart`: botao primario com gradiente
  e resposta a toque Material.
- `lib/screens/tela_login.dart`: somente camada visual `build(...)` refeita;
  mantidos `entrar`, `carregarPreferencias`, `salvarPreferencias`, keys,
  controllers, navegacao e mensagens de erro.
- `lib/main.dart`: MaterialApp usa novo tema, e estado inicial Firebase recebe
  o mesmo fundo.

## Decisoes importantes

- **Tema escuro preparado mas ainda NAO ativado globalmente** (`ThemeMode.light`)
  ate que as telas ainda legadas deixem de fixar cores claras. Ao terminar a
  migracao, trocar para `ThemeMode.system` e testar todas as telas.
- **Dart SDK**: `^3.0.0` no `pubspec.yaml` permite Dart 3.6+, mas a biblioteca
  pode exigir um Flutter mais recente. Conferir `flutter --version`.
- **Biblioteca**: versao declarada no projeto `^5.2.0` (faixa compativel), mas
  nao ha `pubspec.lock` no ZIP original. Rodar `flutter pub get` no ambiente
  onde sera construido o APK e conferir a versao resolvida.
- **Firebase**: chamadas e servicos mantidos; nenhuma estrutura Firestore foi
  alterada.
- **Build original Android**: `android/app/build.gradle.kts` contem um fechamento
  antecipado do bloco `android {}` antes de `defaultConfig`. Arquivo nao foi
  modificado nesta fase, porque a meta da entrega e visual. Precisara ser
  corrigido e validado antes de compilar o APK.

## Validacao no computador com Flutter instalado

```bash
flutter --version
flutter pub get
dart format lib/main.dart lib/theme lib/widgets lib/screens/tela_login.dart
flutter analyze
flutter test
flutter run
# Depois de corrigir e validar o Gradle Android existente:
flutter build apk --release
```

Conferir manualmente: login com credenciais validas e invalidas; lembrar de mim;
redirecionamento automatico; alternar visibilidade da senha; criacao de conta;
Firebase indisponivel; Android pequeno com teclado visivel.

O ambiente de preparacao nao possui Flutter nem Dart instalados. Por isso este
pacote foi validado por inspecao/diff, nao por compilacao ou testes no aparelho.

## Proxima etapa

Tela Inicial: trocar a barra inferior atual por uma implementacao Liquid Glass
compatível com a 5.2.0, preservando o contador de mensagens, os 3 destinos e a
navegacao. Depois, seguir as demais telas progressivamente.

### Referencias

- https://pub.dev/packages/liquid_glass_easy/versions/5.2.0
- https://ahmeedgamil.github.io/liquid_glass_easy/en/lens.html
- https://ahmeedgamil.github.io/liquid_glass_easy/en/lite.html
- https://ahmeedgamil.github.io/liquid_glass_easy/en/efficiency.html
