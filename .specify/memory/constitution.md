<!--
Sync Impact Report
- Version change: N/A (template) → 1.0.0
- Modified principles:
  - [PRINCIPLE_1_NAME] → Spec-First (Especificação Primeiro)
  - [PRINCIPLE_2_NAME] → Test-First (TDD / Contract-First)
  - [PRINCIPLE_3_NAME] → Incremental Changes
  - [PRINCIPLE_4_NAME] → Minimal Breaking Changes & Migration Plans
  - [PRINCIPLE_5_NAME] → Automate Checks (CI + pre-merge scripts)
- Added sections: Constitution Check gate; Requisito de spec de comportamento existente
- Removed sections: None (template placeholders replaced)
- Templates requiring updates:
  - .specify/templates/plan-template.md ✅ updated
  - .specify/templates/spec-template.md ⚠ pending (recomendação: explicitar baseline para mudanças estruturais)
  - .specify/templates/tasks-template.md ✅ reviewed / aligned
- Files created/updated:
  - .specify/memory/constitution.md ✅ overwritten
  - .specify/templates/plan-template.md ✅ updated
  - specs/000-existing-behavior/spec.md ✅ created (placeholder)
- Follow-up TODOs:
  - Integrar `.specify/scripts/powershell/check-prerequisites.ps1` no pipeline CI (se ainda não estiver).
  - Atualizar `spec-template.md` para exigir referência explícita à `specs/000-existing-behavior/spec.md` quando aplicar mudanças quebradoras.
-->

# Constituição do projeto JetBizCard

## Princípios Centrais

### 1. Especificação Primeiro (Spec-First)
- TODO projeto, nova feature, refactor maior, mudança arquitetural ou alteração de contrato entre módulos DEVE começar com uma especificação escrita (`spec.md`) armazenada em `specs/[###-feature-name]/spec.md`.
- PARA mudanças estruturais ou breaking changes é OBRIGATÓRIO ter antes um `specs/000-existing-behavior/spec.md` que documente o comportamento baseline atual.

### 2. Testes Primeiro (Test-First)
- Sempre que aplicável, escrever testes (TDD) ou testes de contrato (Contract-First) antes de implementar. Os testes DEVERÃO falhar inicialmente e depois ser implementados para passar.

### 3. Mudanças Incrementais e Reversíveis
- Mudanças grandes DEVERÃO ser divididas em incrementos pequenos, cada um com sua spec, critérios de aceitação e plano de rollout/rollback.

### 4. Minimizar Quebras e Planejar Migrações
- Alterações que quebram compatibilidade DEVERÃO incluir um `migration.md` no diretório da spec com passos claros de migração, impacto e estratégia de rollout.

### 5. Automatizar e Fazer Cumprir (CI / Pre-merge)
- Gates automáticos DEVERÃO validar a presença de artefatos de spec e testes. O script de verificação presente em `.specify/scripts/powershell/check-prerequisites.ps1` é o ponto de integração recomendado para CI e PRs.

## Constitution Check (Gate antes da Fase 0 - Pesquisa)
Antes de iniciar pesquisa formal (Phase 0) e de permitir trabalho de implementação, os seguintes artefatos DEVEM existir e ser referenciados na PR/branch:
- `specs/[###-feature-name]/spec.md` (obrigatório)
- `specs/[###-feature-name]/plan.md` (obrigatório)
- `specs/[###-feature-name]/research.md` (quando pesquisa adicional for necessária)
- `specs/[###-feature-name]/contracts/` (quando a mudança afeta contratos entre módulos)
- `specs/000-existing-behavior/spec.md` (OBRIGATÓRIO antes de mudanças estruturais ou breaking changes que alterem comportamento existente)

Notas sobre o gate:
- A ausência de qualquer artefato listado deve bloquear a abertura de implementação (Phase 1) até que a lacuna seja documentada e justificada.
- O script `.specify/scripts/powershell/check-prerequisites.ps1` deve ser invocado no CI/PR para validar estes checkpoints automaticamente.

## Fluxo de Trabalho e Requisitos para PRs
- Todo PR que implemente uma mudança coberta por esta Constituição DEVE incluir no corpo do PR:
  - Link para `specs/[###-feature-name]/spec.md` e `plan.md`.
  - Indicação explícita se a mudança é breaking: `BREAKING_CHANGE: yes/no`.
  - Para breaking changes, link para `specs/000-existing-behavior/spec.md` e para `migration.md` (se aplicável).
- PRs automatizados:
  - Executar testes unitários e de integração (quando aplicável).
  - Executar linters e análises estáticas.
  - Executar: powershell -File .\.specify\scripts\powershell\check-prerequisites.ps1
- Falhas em qualquer verificação AUTOMÁTICA devem bloquear merge até correção.

## Governança
- Emendas à Constituição:
  - Emendas menores (texto/clarificação) podem ser ratificadas por 1 mantenedor.
  - Emendas materiais (mudança de princípio, gates, versão major) requerem aprovação de ao menos 2 mantenedores ou um consenso documentado em issue/PR.
  - Toda emenda DEVE incluir um `migration.md` descrevendo impacto e passos de adoção quando aplicável.
- Versão / Ratificação:
  - Formato de versão: MAJOR.MINOR.PATCH (usar PATCH para correções editoriais que não mudam políticas).
  - Versão atual: 1.0.0
  - Ratificada: 2026-03-04
  - Última Emenda: 2026-03-04

## Exigências Operacionais e Padrões
- Critérios de aceitação DEVEM ser escritos em cada spec (cenários Given/When/Then quando aplicável).
- Testes de contrato DEVEM ser incluídos para mudanças que afetam APIs públicas ou contratos entre módulos.
- Backwards compatibility: quando possível, alterar comportamento por meio de flags/feature toggles e rollout gradual.

## Violação e Auditoria
- Pull requests e revisões de código DEVEM verificar conformidade com esta Constituição.
- Auditorias periódicas (p. ex. a cada 6 meses) DEVEM ser conduzidas para confirmar que o processo SDD está sendo seguido.
- Infrações recorrentes devem estar documentadas e resultar em ações de correção (treinamento, revisão de processos, etc.).

---
**Versão**: 1.0.0 | **Ratificada**: 2026-03-04 | **Última Emenda**: 2026-03-04


<!-- End of constitution -->
