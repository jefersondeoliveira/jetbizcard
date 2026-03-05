# Feature Specification: Main Activity (Tela Home)

**Feature Branch**: `001-main-activity`  
**Created**: 2026-03-04  
**Status**: Draft  
**Input**: User description: "Gerar uma especificação detalhada (em Português) do fluxo atual da tela Home — MainActivity — do projeto JetBizCard."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Visualizar cartão de visita (Priority: P1)

O usuário abre o aplicativo e vê sua "business card" (cartão de visita) com nome, cargo, imagem e informações de contato.

**Why this priority**: Tela principal e objetivo central do app; entrega valor imediato ao visualizar e compartilhar informações de contato.

**Independent Test**: Abrir o app e verificar que os elementos principais (imagem, nome, cargo, botões de ação) estão visíveis e corretos.

**Acceptance Scenarios**:

1. **Given** o app é iniciado, **When** a MainActivity é carregada, **Then** o cartão de visita aparece com o nome "Jeferson L.", cargo "Android Compose Programmer", avatar carregado de `res/drawable/profile_image.png` e botão "Portfolio" visível.
2. **Given** que recursos de strings/imagens existem, **When** o app está em modo debug, **Then** as imagens são carregadas de `app/src/main/res/drawable` e strings de `app/src/main/res/values/strings.xml`.

---

### User Story 2 - Mostrar/ocultar portfólio (Priority: P2)

O usuário alterna a visibilidade da seção de portfólio através do botão identificado no código como um `Button` com label "Portfolio".

**Why this priority**: Funcionalidade de interação essencial para demonstrar comportamento dinâmico da tela.

**Independent Test**: Tocar no botão "Portfolio" e verificar a seção `Portfolio` (LazyColumn) é exibida/ocultada adequadamente.

**Acceptance Scenarios**:

1. **Given** a MainActivity visível com portfólio inicialmente oculto, **When** o usuário toca no botão "Portfolio", **Then** a `LazyColumn` com os itens ["Project 1","Project 2","Project 3"] é exibida dentro do Composable `Content()`.
2. **Given** o portfólio está visível, **When** o usuário toca novamente no botão "Portfolio", **Then** a seção é ocultada.

---

### User Story 3 - Comportamento em rotações/telas pequenas (Priority: P3)

O layout se adapta em telas pequenas e ao rotacionar o dispositivo, mantendo a usabilidade e sem perder o estado (por exemplo, portfólio aberto/fechado).

**Why this priority**: Garantir experiência consistente em diferentes tamanhos de tela e orientações.

**Independent Test**: Rotacionar a tela (portrait -> landscape) e verificar que o estado do portfólio persistiu e que textos/imagens não se sobrepõem.

**Acceptance Scenarios**:

1. **Given** o usuário tem o portfólio visível, **When** o dispositivo é rotacionado, **Then** o portfólio permanece visível e o conteúdo é reorganizado adequadamente.
2. **Given** tela pequena (por exemplo, largura < 360dp), **When** o MainActivity é exibida, **Then** os elementos reflow para uma coluna simples e botões permanecem acessíveis.

---

### Edge Cases

- Imagem `res/drawable/profile_image.png` ausente: a Image composable causará erro de recurso; o app deve falhar graciosamente (substituir por placeholder ou não exibir imagem).
- Toggle rápido do botão "Portfolio" pode gerar mudanças de layout rápidas; verificar que não há condições de corrida na atualização do estado.
- Strings ausentes (apenas `app_name` presente): Texto hardcoded no Composable (por exemplo "Jeferson L.") não está localizado. Isso indica falta de internacionalização.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: MainActivity deve exibir um cartão de visita contendo avatar, nome, cargo e informações de contato ao iniciar (implementado por `CreateBizCard()` em `MainActivity.kt`).
- **FR-002**: Deve existir um `Button` com texto "Portfolio" que alterna a visibilidade da seção de portfólio (estado `buttonClickedState` em `CreateBizCard`).
- **FR-003**: O estado de visibilidade do portfólio (`buttonClickedState`) deve ser preservado após rotações de tela — atualmente o estado é mantido por `remember { mutableStateOf(false) }` na composição; para persistência completa, deve-se usar `ViewModel` ou `savedInstanceState`.
- **FR-004**: Imagens devem ser referenciadas por `R.drawable.profile_image` e estar presentes em `app/src/main/res/drawable/profile_image.png`.
- **FR-005**: A lista de portfólio é definida inline como `listOf("Project 1", "Project 2", "Project 3")` em `Content()` e deve permitir extensão para dados dinâmicos.
- **FR-006**: Em telas pequenas, o layout deve permanecer legível e acessível, sem sobreposição de elementos (ver testes de layout responsivo).

### Key Entities

- **BusinessCard**: (conceitual) { nome: String, cargo: String, avatarRes: Int, contatos: List<String> }
- **PortfolioItem**: (conceitual) { title: String, description: String }

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos testes manuais verificam que `CreateBizCard()` mostra o nome "Jeferson L." e cargo "Android Compose Programmer" na inicialização.
- **SC-002**: Ao alternar o portfólio, 95% das interações resultam na mudança de estado visível/oculto dentro de 300ms em dispositivos de teste.
- **SC-003**: Após rotação de tela, o estado do portfólio é preservado em 100% dos testes automatizados quando implementada a persistência adequada (ViewModel/savedInstanceState).
- **SC-004**: Em dispositivos com largura <= 360dp, o layout mantém todos os elementos sem sobreposição em 100% dos screenshots de validação.

## Componentes Visuais (Composables / Views)

Lista de componentes e arquivos reais encontrados no código-fonte:

- `MainActivity` — `app/src/main/java/com/jeferson/lopes/jetbizcard/MainActivity.kt` : Classe `ComponentActivity` que chama `setContent { JetBizCardTheme { Scaffold { CreateBizCard(...) } } }`.

- `CreateBizCard` (Composable) — definido em `MainActivity.kt` (linhas 22..83): monta o Card principal, chama `CreateImageProfile()`, `CreateInfo()` e o `Button` "Portfolio".

- `CreateImageProfile` (Composable) — `MainActivity.kt` (linhas 126..153): Surface circular que mostra `Image(painterResource(id = R.drawable.profile_image))`.

- `CreateInfo` (Composable) — `MainActivity.kt` (linhas 155..185): Coluna com `Text` contendo nome, cargo e handle.

- `Content` (Composable) — `MainActivity.kt` (linhas 86..120): Surface que contém `Portfolio()`.

- `Portfolio` (Composable) — `MainActivity.kt` (linhas 90..124): `LazyColumn` que consome `List<String>` (itens: "Project 1", "Project 2", "Project 3").

- `GreetingPreview` (Preview Composable) — `MainActivity.kt` (linhas 188..204): preview para o Compose.

Hierarquia/estrutura (simplificada):

- Scaffold
  - CreateBizCard
    - Box
      - Card
        - Column
          - CreateImageProfile
          - HorizontalDivider
          - CreateInfo
          - Button ("Portfolio")
          - Content (conditionally shown)
            - Surface
              - Portfolio (LazyColumn)
                - Card (por item)
                  - Row
                    - CreateImageProfile (thumbnail)
                    - Column (Texts)

## Fluxo de Dados (detalhado)

- Quais dados são exibidos:
  - Nome: hardcoded "Jeferson L." em `CreateInfo()`.
  - Cargo: hardcoded "Android Compose Programmer" em `CreateInfo()`.
  - Handle: hardcoded "@jefersonlopes".
  - Avatar: recurso `R.drawable.profile_image` em `CreateImageProfile()`.
  - Portfólio: lista hardcoded `listOf("Project 1", "Project 2", "Project 3")` em `Content()`.

- Origem dos dados:
  - Hardcoded nos Composables dentro de `MainActivity.kt`.
  - Strings.xml contém apenas `app_name`.
  - Recursos de imagem em `app/src/main/res/drawable/profile_image.png`.

- Eventos de UI e handlers:
  - `Button(onClick = { buttonClickedState.value = !buttonClickedState.value })` — alterna `buttonClickedState` (visibilidade do portfólio).
  - `LazyColumn` items não possuem `onClick` atualmente; não há navegação por clique de item implementada.

- Estados e mudanças de estado:
  - `buttonClickedState` (mutableStateOf(Boolean)) — controla se `Content()` é exibido.
  - Estado de composição: `remember` escopo local; não persiste por recomposição completa (ex: processo kill) ou por mudança de atividade sem salvar estado.

## Assets e Recursos (caminhos reais)

- `app/src/main/res/drawable/profile_image.png` — avatar exibido em `CreateImageProfile()`.
- `app/src/main/res/drawable/ic_launcher_foreground.xml` e `ic_launcher_background.xml` — ícones do app.
- `app/src/main/res/values/strings.xml` — contém `<string name="app_name">JetBizCard</string>`.
- `app/src/main/AndroidManifest.xml` — registra `MainActivity` como `android:name=".MainActivity"`.

## Navigation / Intents

- Não há NavHost ou Navigation component utilizado no projeto atual.
- Não há Intents explícitos disparados a partir de `MainActivity` no código observado (por exemplo, `startActivity()` ou `Intent.ACTION_SEND`).
- A interação atual é local à Activity através de Composables; se necessário, cliques em itens de portfólio podem ser estendidos para abrir intents de URL ou navegar para outra Activity/Composable.

## Regras de UI / Negócio e Validações

- O botão "Portfolio" alterna visibilidade; não há validação de dados inseridos nesta tela (nenhum campo editável).
- Regras implicadas:
  - O avatar deve manter proporção e ser circular (Surface com CircleShape).
  - Os textos principais (nome/cargo) usam estilos `MaterialTheme.typography` e cor `colorScheme.primary`.
  - Itens do portfólio devem ser renderizados como Cards dentro de um `LazyColumn` com espaçamento adequado.

## Critérios de Aceitação (Given/When/Then)

1) Carregamento inicial
- Given: App não foi iniciado
- When: Usuário abre o app
- Then: `CreateBizCard()` é exibido com nome "Jeferson L.", cargo "Android Compose Programmer", avatar carregado de `res/drawable/profile_image.png` e botão "Portfolio" visível.

2) Mostrar/ocultar portfólio
- Given: `CreateBizCard()` carregado com portfólio oculto
- When: Usuário toca no botão "Portfolio"
- Then: `Content()` é exibido contendo `LazyColumn` com os três projetos listados.

3) Comportamento em telas pequenas/rotacionadas
- Given: Portfólio visível (ou oculto)
- When: Usuário rotaciona a tela ou troca para dispositivo pequeno
- Then: O estado (visível/oculto) é preservado durante rotação e layout adapta-se sem sobreposição.

## Testes recomendados

### Testes Unitários (Kotlin/JUnit)
- Testar lógica de transformação de dados (se extraída para funções) — local sugerido: `app/src/test/java/com/jeferson/lopes/jetbizcard/`.
- Testar que `Portfolio` renderiza a quantidade correta de itens quando passado `listOf("Project 1", "Project 2", "Project 3")` — local sugerido: `app/src/test/java/com/jeferson/lopes/jetbizcard/ui/`.

### Testes de UI (Compose Test / Espresso)
- Compose test: Verificar que `CreateBizCard()` exibe os Texts esperados e a imagem com contentDescription "profile image" — local sugerido: `app/src/androidTest/java/com/jeferson/lopes/jetbizcard/ui/`.
- Compose test: Testar o clique no botão "Portfolio" alterna a presença de `LazyColumn` com itens.
- Espresso (se necessário): Launch Activity e verificar elementos na view hierarchy.

Sugestão de nomes/locais de arquivo:
- `app/src/androidTest/java/com/jeferson/lopes/jetbizcard/MainActivityTest.kt` (UI smoke tests)
- `app/src/androidTest/java/com/jeferson/lopes/jetbizcard/CreateBizCardTest.kt` (Compose tests)

## Edge cases e erros conhecidos

- Falta do recurso `R.drawable.profile_image` causará falha no `painterResource` durante execução; comportamento observado: crash de recurso ausente.
- Strings hardcoded implicam falta de suporte a i18n.
- Estado do portfólio mantido apenas com `remember` não sobrevive a processo restart.
- Performance: `LazyColumn` para 3 itens é trivial; se a lista crescer, considerar otimizações (imagens carregadas eficientemente).

## Passos para validação manual (smoke test)

1. Build e instalar no dispositivo/emulador (recomendações de comandos Gradle):

```powershell
# No Windows PowerShell, a partir da raiz do repo
./gradlew.bat :app:assembleDebug; ./gradlew.bat :app:installDebug
```

2. Abrir o app no emulador/dispositivo.
3. Verificar na inicialização: nome "Jeferson L.", cargo "Android Compose Programmer", imagem carregada e botão "Portfolio".
4. Tocar em "Portfolio" e verificar que aparecem 3 cards com títulos "Project 1", "Project 2", "Project 3".
5. Rotacionar o dispositivo e confirmar o estado do portfólio é preservado.

## Observabilidade e pontos para métricas

- Logs recomendados (pontos):
  - Info ao iniciar `MainActivity.onCreate()` (ex.: "MainActivity started").
  - Debug quando o botão "Portfolio" é clicado (ex.: "Portfolio toggled: true/false").
  - Error log se falha ao carregar recurso de imagem.

- Pontos para métricas:
  - Contador de toggles do portfólio (quantas vezes usuários expandem/colapsam) — útil para entender uso.
  - Tempo médio entre click e renderização da seção de portfólio (UI responsiveness).

## Riscos ao refatorar

- Mover `buttonClickedState` para um ViewModel muda semântica de persistência: é desejável para sobrevivência a rotações, mas exige alterar assinatura dos Composables para injetar ViewModel/estado.
- Substituir recursos hardcoded por strings.xml e internacionalização exige revisar todos os textos no Composable.
- Alterar a hierarquia de Composables pode afetar previews e testes existentes; atualizar testes necessários.

## Assunções

- O projeto é um tutorial/simples exemplo: dados são hardcoded intencionalmente.
- Não há Navigation component configurado atualmente.
- O autor do projeto prefere keep-it-simple para aprendizado, então mudanças maiores (ViewModel, repositório de dados) são opcionais.

## Próximos passos sugeridos

- Migrar `buttonClickedState` para `ViewModel` ou `rememberSaveable` para persistência de estado.
- Externalizar textos para `strings.xml` para i18n.
- Adicionar testes Compose em `app/src/androidTest` para os cenários descritos.
