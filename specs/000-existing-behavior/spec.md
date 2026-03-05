# Spec: Comportamento Existente — JetBizCard

**Propósito**
Documentar o comportamento atual do aplicativo JetBizCard antes de qualquer modificação estrutural ou breaking change.

**Autor**: Jeferson Lopes
**Data**: 2026-03-04

## Sumário Executivo
Resumo curto do que o app faz hoje (por exemplo: "Aplicativo Android em Kotlin + Jetpack Compose que exibe um cartão de visita digital com imagem de perfil, nome, profissão, botão para mostrar portfólio com lista de projetos rolável").

## Cenários de Usuário Principais
- US1: Ver cartão de visita com nome, profissão e handle.
  - Dado que o app abre na tela principal,
  - Quando o usuário vê o cartão,
  - Então o nome, profissão, handle e imagem de perfil são exibidos corretamente.

- US2: Alternar seção de portfólio.
  - Dado que o usuário está na tela principal,
  - Quando o usuário pressiona o botão "Portfólio",
  - Então a seção de portfólio é exibida com uma lista de projetos rolável.

## Telas / UI Importante
- Tela Principal: `MainActivity` / Composable principal que contém:
  - Imagem de perfil
  - Nome (Text)
  - Profissão (Text)
  - Handle (Text)
  - Botão "Portfólio"
  - Seção de portfólio (Column/LazyColumn)

## Arquivos / Entrypoints Relevantes
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/.../MainActivity.kt` (ou o caminho equivalente em `java/` no projeto)
- `app/src/main/res/` (layouts, drawables usados)

## APIs / Contratos Internos
- Não há APIs externas públicas (app standalone).  
- Contratos entre módulos: caso o projeto evolua para múltiplos módulos, este spec servirá de baseline para comparação.

## Dados de Teste / Observabilidade
- Recursos de imagem em `res/drawable/` (perfil).
- Logs atuais:
  - Verificar uso de Logcat para eventos críticos (boot, erros de UI).

## Não-funcionais / Restrições
- Plataforma alvo: Android (versão mínima: verificar `build.gradle.kts` se necessário)
- Linguagem: Kotlin + Jetpack Compose
- Expectativa: App simples, sem backend.

## Riscos Conhecidos
- Quebras possíveis ao refatorar Composables ou ao modularizar a app sem uma spec clara.
- Dependências de versão do Compose/Gradle podem afetar compatibilidade.

## Passos para Validação (smoke test)
1. Buildar e instalar o app em um emulador ou dispositivo.
2. Abrir o app e verificar a tela principal exibe nome, profissão e imagem.
3. Pressionar o botão "Portfólio" e validar que a lista aparece e é rolável.

## Notas / Observações
- Antes de qualquer alteração estrutural, referenciar este documento e anotar diferenças esperadas.

---

**Assinatura**: __________________    **Data**: __________
