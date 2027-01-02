# Contrato OpenAPI de la primera rebanada vertical V1

**Versión de revisión:** 10<br>
**Fecha:** 17 de agosto de 2026<br>
**Fase:** 3 — Contrato ejecutable previo a Fase 5<br>
**Estado:** manifiesto vigente sincronizado; rutas AFO-39 aprobadas documentalmente y pendientes del PR BACK<br>
**Fuente canónica:** [`allfitone/packages/contracts/openapi/allfit-v1.openapi.yaml`](https://github.com/allfitone/allfitone/blob/main/packages/contracts/openapi/allfit-v1.openapi.yaml)<br>
**Deriva de:** [`V1_OPERATIONS_MATRIX.md`](./V1_OPERATIONS_MATRIX.md), [`V1_SPACE_STUDIO_API_CONTRACTS.md`](./V1_SPACE_STUDIO_API_CONTRACTS.md), [`V1_IDEMPOTENCY_CONTRACT.md`](./V1_IDEMPOTENCY_CONTRACT.md) y [`V1_DEGRADATION_AND_RECOVERY_MATRIX.md`](./V1_DEGRADATION_AND_RECOVERY_MATRIX.md)

## 1. Decisión

La primera rebanada vertical ya tiene un contrato OpenAPI 3.1 canónico, cerrado y validable antes de implementar sus handlers. ADR-029 ubica su fuente ejecutable junto al código consumidor en el monorepo `allfitone`; este documento conserva el contexto y la trazabilidad. El archivo YAML fija:

- rutas, métodos y parámetros;
- DTOs exactos con objetos cerrados mediante `additionalProperties: false`;
- ejemplos completos de request y response;
- respuestas de error `application/problem+json`;
- autenticación, idempotencia y concurrencia optimista;
- política de caché por operación;
- relación exacta con la operación `OP-*`;
- política separada de URLs firmadas Space y proxy autenticado Studio.

Los P1/P2 contractuales de Nutrición quedan resueltos en esta revisión: el contrato separa requests self/profesional, protege medios Studio mediante proxy autenticado y publica autoría mínima consistente. La baseline completa queda recertificada para iniciar Fase 5. Una ruta de producto estable que no está en el YAML sigue sin autorización para implementarse. Solo una ruta operacional o provisional puede existir fuera de `paths`, siempre que figure en la lista auditable `x-allfit-contract-gate.exclusions`; esas exclusiones no constituyen contratos para clientes.

## 2. Alcance implementable

El manifiesto ejecutable vigente contiene cuarenta y cinco operaciones HTTP
sobre cuarenta y una rutas. La tabla siguiente conserva los hitos originales y
añade el ciclo completo de invitaciones de equipo; el YAML y el manifiesto
generado son el inventario exhaustivo.

| Paso | Método y ruta | Operación | Request | Response | Caché |
| --- | --- | --- | --- | --- | --- |
| Iniciar autenticación Studio | `GET /studio/v1/auth/start` | `OP-IDN-025` | sin body; query opcional `reauthenticate` o `method=google` | `302` hacia WorkOS + cookie temporal de `state` | `no-store` |
| Sign in to Studio with a password | `POST /studio/v1/auth/sessions` | `OP-IDN-076` | exact `Origin` + email and password | `204` + opaque cookie; `401` for any wrong credential; `403` from another origin | `no-store` |
| Create a Studio account | `POST /studio/v1/auth/registrations` | `OP-IDN-077` | exact `Origin` + email and password | `202` always; `400` only for a weak password or malformed address | `no-store` |
| Verify the Studio code | `POST /studio/v1/auth/registrations/verification` | `OP-IDN-078` | exact `Origin` + email, password and six-digit code | `204` + opaque cookie; `401` otherwise | `no-store` |
| Request Studio password recovery | `POST /studio/v1/auth/password-resets` | `OP-IDN-079` | exact `Origin` + email | `202` always | `no-store` |
| Completar autenticación Studio | `GET /studio/v1/auth/callback` | `OP-IDN-026` | query `code`, `state` | `303` a Studio + cookie opaca; `303` to the landing with `?access=expired` and no cookie when the `state` expired | `no-store` |
| Consultar sesión Studio | `GET /studio/v1/session` | `OP-IDN-027` | `cookieAuth` | `StudioSession` | `private, no-store` |
| Cerrar sesión Studio | `POST /studio/v1/auth/logout` | `OP-IDN-028` | `Origin` exacto + cookie opcional + `reason` (`manual`, `inactivity` o `recovery`) | `303` hacia logout alojado | `no-store` |
| Leer mis preferencias de Studio | `GET /studio/v1/me/preferences` | `OP-IDN-068` | `cookieAuth` | `StudioPreferences`, con `theme` en `null` hasta que la persona elige | `private, no-store` |
| Guardar mis preferencias de Studio | `PUT /studio/v1/me/preferences` | `OP-IDN-069` | `Origin` exacto + headers de comando + `StudioPreferencesPut` | `StudioPreferences`; `Idempotent-Replay` en un reintento | `no-store` |
| Resolver invitación de equipo | `POST /studio/v1/invitations/resolve` | `OP-IDN-016` | `TeamInvitationResolveRequest` con token en cuerpo | `TeamInvitationPresentation` sin email | `no-store` |
| Decidir invitación de equipo | `POST /studio/v1/invitations/decisions` | `OP-IDN-009` | headers de comando + token/decisión en cuerpo | `TeamInvitationDecisionResult` | `no-store` |
| Emitir/listar invitaciones de equipo | `POST/GET /studio/v1/organizations/{organizationId}/invitations` | `OP-ORG-005/016` | comando de emisión / filtros y cursor | invitación creada / `TeamInvitationPage` | `no-store` |
| Revocar invitación de equipo | `POST /studio/v1/organizations/{organizationId}/invitations/{invitationId}/revocation` | `OP-ORG-006` | headers de comando + objeto vacío | `TeamInvitationRevoked` | `no-store` |
| Publicar versión | `POST /studio/v1/organizations/{organizationId}/programs/{programId}/versions` | `OP-PLN-008` | `ProgramVersionCreate` | `ProgramVersion` | `no-store` |
| Asignar versión | `POST /studio/v1/organizations/{organizationId}/relationships/{relationshipId}/assignments` | `OP-PLN-010` | `ProgramAssignmentCreate` | `ProgramAssignment` | `no-store` |
| List a relationship's assignments | `GET /studio/v1/organizations/{organizationId}/relationships/{relationshipId}/assignments` | `OP-PLN-018` | `limit`, `cursor` | `RelationshipAssignmentPage` | `private, no-store` |
| Move a managed session | `PATCH /studio/v1/organizations/{organizationId}/planned-sessions/{plannedSessionId}` | `OP-PLN-012` | `PlannedSessionReschedule` | `RelationshipAssignmentSession` | `no-store` |
| Read what an assignment prescribes | `GET /studio/v1/organizations/{organizationId}/assignments/{assignmentId}/prescription` | `OP-PLN-037` | — | `AssignmentPrescription` | `private, no-store` |
| Adjust a prescription | `POST /studio/v1/organizations/{organizationId}/assignments/{assignmentId}/prescription-revisions` | `OP-PLN-013` | `PrescriptionRevisionCreate` | `PrescriptionRevision` | `no-store` |
| Cancel a managed assignment | `POST /studio/v1/organizations/{organizationId}/assignments/{assignmentId}/cancellation` | `OP-PLN-014` | command headers + empty object | `AssignmentCancellation` | `no-store` |
| Search movements, ours included | `GET /studio/v1/organizations/{organizationId}/movements` | `OP-CAT-009` | query `q`, `discipline`, `include_archived`, `limit`, `cursor` | `StudioMovementPage` | `private, no-store` |
| Create our own movement | `POST /studio/v1/organizations/{organizationId}/movements` | `OP-CAT-001` | `OrganizationMovementCreate` | `OrganizationMovement` (`201`, `Location`) | `private, no-store` |
| Read a movement | `GET /studio/v1/organizations/{organizationId}/movements/{movementId}` | `OP-CAT-010` | path | `OrganizationMovement` | `private, no-store` |
| Edit our own movement | `PATCH /studio/v1/organizations/{organizationId}/movements/{movementId}` | `OP-CAT-002` | `OrganizationMovementUpdate` | `OrganizationMovement` | `private, no-store` |
| Archive our own movement | `POST /studio/v1/organizations/{organizationId}/movements/{movementId}/archival` | `OP-CAT-003` | command headers, no body | `OrganizationMovement` | `private, no-store` |
| Consultar agenda | `GET /space/v1/agenda` | `OP-PLN-016` | query `from`, `to`, `limit`, `cursor` | `AgendaPage` | `private, max-age=0, must-revalidate` + `ETag` |
| Iniciar intento | `POST /space/v1/planned-sessions/{plannedSessionId}/attempts` | `OP-EXE-001` | `AttemptCreate` | `Attempt` | `no-store` |
| Iniciar sesión libre | `POST /space/v1/executions` | `OP-EXE-004` | `FreeSessionCreate` | `FreeSession` | `no-store` |
| Listar mis invitaciones de cliente | `GET /space/v1/client-invitations` | `OP-IDN-056` | sin body | `ClientInvitationPendingList` | `no-store` |
| Leer una invitación de cliente por id | `GET /space/v1/client-invitations/{invitationId}` | `OP-REL-015` | path | `ClientInvitationPresentation` | `no-store` |
| Decidir una invitación de cliente | `POST /space/v1/client-invitations/decisions` | `OP-IDN-009` | `ClientInvitationDecisionCreate` con `token` o `invitation_id`, y opcionalmente `program_decision` y `timezone` | `ClientInvitationDecisionResult` | `no-store` |
| Leer el historial de mi relación | `GET /space/v1/relationships/{relationshipId}/events` | `OP-REL-014` | query `limit`, `cursor` | `RelationshipHistoryPage` | `private, no-store` |
| Decidir una suplencia | `POST /space/v1/relationships/{relationshipId}/substitutions/{substitutionId}/decision` | `OP-REL-005` | `SubstitutionDecisionCreate` | `RelationshipSubstitutionDecision` | `no-store` |
| Terminar mi relación | `POST /space/v1/relationships/{relationshipId}/termination` | `OP-REL-007` | `RelationshipTerminationCreate` | `MyRelationshipTermination` | `no-store` |
| Guardar resultados | `PUT /space/v1/executions/{executionId}/results` | `OP-EXE-005` | `ExecutionResultsReplace` | `ExecutionResultsState` | `no-store` |
| Finalizar ejecución | `POST /space/v1/executions/{executionId}/finalize` | `OP-EXE-006` | `ExecutionFinalize` | `ExecutionFinalized` | `no-store` |
| Listar resultados autorizados | `GET /studio/v1/organizations/{organizationId}/clients/{personId}/executions` | `OP-EXE-017` | query `limit`, `cursor` | `AuthorizedExecutionPage` | `private, no-store` |
| Leer resultado autorizado | `GET /studio/v1/organizations/{organizationId}/clients/{personId}/executions/{executionId}` | `OP-EXE-018` | path | `AuthorizedExecution` | `private, no-store` |
| Leer el progreso autorizado | `GET /studio/v1/organizations/{organizationId}/clients/{personId}/progress` | `OP-EXE-019` | query `timezone`, `period`, `count` | `ClientProgress` | `private, no-store` |
| Dejar una observación | `POST /studio/v1/organizations/{organizationId}/clients/{personId}/observations` | `OP-EXE-010` | `ProfessionalObservationCreate` | `ProfessionalObservation` | `no-store` |
| Corregir mi observación | `POST /studio/v1/organizations/{organizationId}/observations/{observationId}/revisions` | `OP-EXE-011` | `ProfessionalObservationRevisionCreate` | `ProfessionalObservation` | `no-store` |
| Propose a correction | `POST /studio/v1/organizations/{organizationId}/clients/{personId}/correction-proposals` | `OP-EXE-012` | `CorrectionProposalCreate` | `ProposedCorrection` (`201`) | `no-store` |
| List the corrections I proposed | `GET /studio/v1/organizations/{organizationId}/correction-proposals` | `OP-EXE-020` | query `status`, `limit`, `cursor` | `ProposedCorrectionPage` | `private, no-store` |
| List the corrections proposed to me | `GET /space/v1/correction-proposals` | `OP-EXE-020` | query `status`, `limit`, `cursor` | `CorrectionProposalPage` | `no-store` |
| Accept or reject a correction | `POST /space/v1/correction-proposals/{proposalId}/decision` | `OP-EXE-013` | `CorrectionDecisionCreate` | `CorrectionProposal` | `no-store` |
| Ocultar una sesión a una relación | `PUT /space/v1/executions/{executionId}/visibility` | `OP-PRV-006` | `SessionVisibilityDenialCreate` | `SessionVisibilityDenial` | `no-store` |
| Volver a compartirla | `DELETE /space/v1/executions/{executionId}/visibility/{relationshipId}` | `OP-PRV-007` | path | `SessionVisibilityDenial` | `no-store` |
| Listar mis ocultaciones | `GET /space/v1/visibility-denials` | `OP-PRV-017` | query `limit`, `cursor` | `SessionVisibilityDenialPage` | `private, no-store` |
| Read a client's training profile | `GET /studio/v1/organizations/{organizationId}/clients/{personId}/profile` | `OP-IDN-018` | path | `ClientTrainingProfile` | `private, no-store` |
| Read a client's body progress | `GET …/clients/{personId}/body-progress` | `OP-IDN-019` | query `limit`, `cursor` | `ClientBodyProgressPage` | `private, no-store` |
| List the photos she shows this gym | `GET …/clients/{personId}/body-photos` | `OP-IDN-059` | query `limit`, `cursor` | `ClientBodyPhotoPage` | `private, no-store` |
| Open one of them | `GET …/clients/{personId}/body-photos/{photoId}/content` | `OP-IDN-060` | path + cookie | `image/jpeg` bytes | `private, no-store` |
| Read a client's health context | `GET …/clients/{personId}/health-context` | `OP-IDN-020` | query `limit`, `cursor` | `ClientHealthContextPage` | `private, no-store` |
| Find a client by name | `GET /studio/v1/organizations/{organizationId}/clients` | `OP-REL-010` | query `status`, `q`, `limit`, `cursor` | `ClientDirectoryPage` | `private, no-store` |
| Open the card of a client | `GET /studio/v1/organizations/{organizationId}/clients/{personId}` | `OP-REL-019` | path | `StudioClientCard` | `private, no-store` |
| See what needs attention today | `GET /studio/v1/organizations/{organizationId}/today` | `OP-REL-020` | path, query | `StudioToday` | `private, no-store` |
| Show a body photo to a gym | `PUT /space/v1/body-photos/{photoId}/shares` | `OP-IDN-061` | `BodyPhotoShareCreate` | `BodyPhotoShare` | `no-store` |
| Stop showing it | `DELETE /space/v1/body-photos/{photoId}/shares/{relationshipId}` | `OP-IDN-062` | path | `BodyPhotoShare` | `no-store` |
| Listar lo que comparto | `GET /space/v1/consents` | `OP-PRV-013` | sin body | `SpaceConsentList` | `private, no-store` |
| Revocar consentimiento | `POST /space/v1/consents/{grantId}/revocation` | `OP-PRV-005` | sin body | `ConsentRevocation` | `no-store` |
| Read my Fitness ID | `GET /space/v1/fitness-id` | `OP-EXE-033` | query `timezone` | `SpaceFitnessId` | `no-store` |
| Read who read my data | `GET /space/v1/access-events` | `OP-PRV-015` | query `limit`, `cursor`, `scope_code` | `MyAccessEventPage` | `private, no-store` |
| Registrar/listar comidas | `POST/GET /space/v1/nutrition/meals` | `OP-NUT-001/002` | `NutritionMealCreate` / query | `NutritionMeal` / `NutritionMealPage` | `no-store` |
| Revisar/eliminar comida | `PATCH/DELETE /space/v1/nutrition/meals/{mealId}` | `OP-NUT-003/004` | `NutritionMealPatch` / sin body | `NutritionMeal` / `204` | `no-store` |
| Resumen personal | `GET /space/v1/nutrition/daily-summaries` | `OP-NUT-005` | rango | `NutritionDailySummaryPage` | `private, no-store` |
| Metas personales | `GET /space/v1/nutrition/goals` | `OP-NUT-006` | sin body | `NutritionGoals` | `private, no-store` |
| Publicar meta personal | `POST /space/v1/nutrition/goals/versions` | `OP-NUT-007` | `SelfNutritionGoalVersionCreate` | `NutritionGoalVersion` | `no-store` |
| Decidir propuesta | `POST /space/v1/nutrition/goal-versions/{id}/decision` | `OP-NUT-008` | `NutritionGoalDecisionCreate` | `NutritionGoalDecision` | `no-store` |
| Leer comidas Studio | `GET /studio/v1/organizations/{organizationId}/clients/{personId}/nutrition/meals` | `OP-NUT-009` | rango/cursor | `AuthorizedNutritionMealPage` | `private, no-store` As built (STUDIO-61): `listAuthorizedClientNutritionMeals`, `cookieAuth`, `200 ClientNutritionMealPage` (`applied_scope`, `photo_scope`, `data`, `page`), 400/401/403/404/422/503. |
| Obtener foto Studio | `GET .../nutrition/meals/{mealId}/photo` | `OP-NUT-013` | path + bearer | bytes JPEG/PNG/WebP | `private, no-store` As built (STUDIO-65): `getAuthorizedClientNutritionMealPhoto`, `cookieAuth`, `image/jpeg` only, 401/404/503. |
| Leer resúmenes Studio | `GET .../nutrition/daily-summaries` | `OP-NUT-010` | rango | `NutritionDailySummaryPage` | `private, no-store` As built (STUDIO-62): `listAuthorizedClientNutritionDailySummaries`, `200 ClientNutritionDailySummaryPage`. |
| Leer/proponer guía Studio | `GET/POST .../nutrition/goals/versions` | `OP-NUT-011/012` | query / `ProfessionalNutritionGoalVersionCreate` | `NutritionGoalVersionPage` / `NutritionGoalVersion` | `private, no-store` / `no-store` As built (STUDIO-63/64): `listAuthorizedClientNutritionGoalVersions` (`200 ClientNutritionGoalHistory`) and `proposeClientNutritionGoalVersion` (`201 ClientNutritionGoalVersion`; 403 `NutritionProposalForbidden`, 409 `NutritionProposalConflict`, 415, 422, 503). The frozen read is `listFrozenNutritionGoalVersions` (`200 FrozenNutritionGoalVersionPage`). |
| Open a historical access case | `POST /studio/v1/organizations/{organizationId}/historical-access-cases` | `OP-PRV-018` | `HistoricalAccessCaseCreate` + command headers | `201 HistoricalAccessCase` | `no-store` |
| List historical access cases | `GET /studio/v1/organizations/{organizationId}/historical-access-cases` | `OP-PRV-025` | query `relationship_id`, `limit`, `cursor` | `HistoricalAccessCasePage` | `private, no-store` |
| Close a historical access case | `POST …/historical-access-cases/{caseId}/closure` | `OP-PRV-019` | command headers, no body | `HistoricalAccessCase` | `no-store` |
| Read an ended relationship through a case | `GET /studio/v1/organizations/{organizationId}/historical-relationships/{relationshipId}` | `OP-PRV-020` | header `X-Historical-Access-Case` | `HistoricalRelationship` | `private, no-store` |
| List its frozen sessions | `GET …/historical-relationships/{relationshipId}/executions` | `OP-PRV-020` | header `X-Historical-Access-Case`; query `limit`, `cursor` | `FrozenExecutionPage` | `private, no-store` |
| Read what could be asked of a client | `GET /studio/v1/organizations/{organizationId}/relationships/{relationshipId}/scope-requests` | `OP-PRV-027` | path | `RelationshipScopeRequestState` | `private, no-store` |
| Ask a client for more | `POST …/relationships/{relationshipId}/scope-requests` | `OP-PRV-026` | `ScopeRequestCreate` + command headers | `201 ScopeRequest` | `no-store` |
| List what her gyms ask her | `GET /space/v1/scope-requests` | `OP-PRV-028` | bearer | `SpaceScopeRequestList` | `private, no-store` |
| Answer a scope request | `POST /space/v1/scope-requests/{scopeRequestId}/decision` | `OP-PRV-029` | `SpaceScopeRequestDecisionCreate` + command headers | `SpaceScopeRequestDecision` | `no-store` |
| Read one frozen session | `GET …/historical-relationships/{relationshipId}/executions/{executionId}` | `OP-PRV-020` | header `X-Historical-Access-Case` | `FrozenExecution` | `private, no-store` |
| List its frozen body measurements | `GET …/historical-relationships/{relationshipId}/body-progress` | `OP-PRV-020` | header `X-Historical-Access-Case`; query `limit`, `cursor` | `FrozenBodyProgressPage` | `private, no-store` |

**Authorized executions and session visibility (STUDIO-47/48).**

- **Studio.** `OP-EXE-018` moves from `bearerAuth` to `cookieAuth`, like every Studio read. `AuthorizedExecution` is reshaped as an `AuthorizedExecutionSummary` (`origin` as `AuthorizedExecutionOrigin`, `planned_session_id`, `applied_scope`) plus the recorded results. Those results reuse the item schemas `ExecutionDetail` already had, now named and shared: `ExecutionDetailSegment`, `ExecutionDetailStrengthSet`, `ExecutionDetailEnduranceLap`, `ExecutionDetailIntervalResult`, `ExecutionDetailRoundResult` and `ExecutionDetailMobilityResult`.
- **Removed.** `AuthorizedStrengthSet` and `MeasuredValue` are gone, with pain and body weight: the detail no longer carries them at all.
- **Space.** It adds `SessionVisibilityDenialCreate` (`{relationship_id}`, nothing else), `SessionVisibilityDenial` and `SessionVisibilityDenialPage`. Both commands take `Idempotency-Key` and `Command-Id`.

**Progress and observations (STUDIO-49..51).**

- **Studio.** All three operations are under the tag *Studio Execution* and use `cookieAuth`.
  - `ClientProgress` carries `period`, `sources` (each grant's code and version), `algorithm`, `periods` (reusing `SpacePeriodMuscle`) and `movements`. A movement's `name` is null when it is one of her own. There is no adherence, programme or body weight.
  - Both commands take `Idempotency-Key` and `Command-Id`. They declare `403` as `ScopeRequired` and `409` as `ObservationConflict`: `stale-draft` with `current_state`, `service-paused`, `conflict` or `idempotency-in-progress`.
- **OP-EXE-018.** `AuthorizedExecution` gains a required `observations` array of `ProfessionalObservation` (`category`, `provenance`, `content`, `revision_number`, `author_name`, `authored_by_me`).

**Correction proposals (STUDIO-52/53, HU-SP-062/063).**

- **Studio.** Both operations are under the tag *Studio Execution* and use `cookieAuth`.
  - `CorrectionProposalCreate` is `{execution_id, set_order, field, value, unit, reason}`. `field` is a `CorrectionField` (`achieved_reps`, `load`, `rpe`), and `unit` is a mass unit for a load, absent or null otherwise.
  - The command takes `Idempotency-Key` and `Command-Id` and answers `201`. It declares `403` as `ScopeRequired`, `404`, `409` as `CorrectionConflict` and `422` as `ValidationFailed`.
  - `ProposedCorrection` carries `client {person_id, name}`, a nullable `target {execution_id, set_order}`, `field`, `proposed`, `reason`, `status`, `cancel_reason`, `created_at`, `expires_at` and `settled_at`. It never carries her value.
  - The list declares `403` as `Forbidden` and `422`.
- **Space.** Both operations are under the tag *Space Execution* and use `bearerAuth`.
  - `CorrectionProposal` carries `execution_id`, `set_order`, `movement_id`, `movement_name`, `field`, `current` and `proposed` (each a `CorrectionValue {value, unit}`), `reason`, the state and its instants, `proposer_name` and `organization_name`.
  - `CorrectionDecisionCreate` is `{decision}`, `accept` or `reject`. The decision takes `Idempotency-Key` and `Command-Id` and declares `404` and `409` as `CorrectionConflict`. A bad request is `400`.
- **Shared.** `CorrectionProposalStatus` (`pending`, `accepted`, `rejected`, `expired`, `cancelled`), where `expired` includes a proposal past its thirty days that no sweep has marked yet. `CorrectionCancelReason` is nullable: `target_changed`, `session_annulled`, `session_hidden` or `relationship_terminated`. Since STUDIO-77 only Space uses it; Studio's `ProposedCorrection` uses `ProposedCorrectionCancelReason`, which says `session_unavailable` for both sessions (see below). The query parameter `CorrectionProposalStatusFilter` filters both lists. The response `CorrectionConflict` is `conflict` (the field already waits on her, she has no address, the proposal is no longer open, its set moved on, or the idempotency identity was reused), `service-paused`, or `idempotency-in-progress` with `Retry-After`.
- **Error mapping.**
  - **Studio:** AF430 → `403 scope-required` naming the scope; `42501` → `403`; `P0002` → `404`; AF424 → `409 service-paused`; `23505`, `P0004` and `55000` → `409 conflict`; `40001` → `409 idempotency-in-progress`; `22023` (and `22P02`, `23514`) → `422`. Its `errors[]` carry the database's codes with paths `/execution_id`, `/set_order`, `/field`, `/value`, `/unit` and `/reason`.
  - **Space:** `42501` → `403`; `P0002` → `404`; `22023` and `23514` → `400`; `23505`, `40001` and `55000` → `409 conflict`.

**A gym's own movements (STUDIO-57..60).**

- **Studio.** All five operations are under the new tag *Studio Catalog*, use `cookieAuth`, require the exact Studio `Origin` and answer `private, no-store` (`x-allfit-cache: private-no-store`, response header `PrivateNoStore`). The three commands take `Idempotency-Key` and `Command-Id`. A new path parameter, `MovementId`.
  - `OrganizationMovementCreate` is `{discipline_code, name, aliases?, equipment?, variant?}`. `variant` is a `MovementVariantInput` `{movement_id, relation, note?}`, and `relation` a `MovementRelation` (`variant`, `regression`, `progression`).
  - `OrganizationMovementUpdate` is `{expected_revision, discipline_code?, name?, aliases?, equipment?, variant?}` with at least one change (`minProperties: 2`). A list replaces the whole list, and `variant: null` removes the variant.
  - `OrganizationMovement` carries `id`, `name`, `discipline_code`, `scope` (`MovementScope`: `global` or `organization`), `archived`, `revision`, `aliases`, `equipment`, `muscles`, `variant_of` (a `MovementVariantOf {id, name, relation, note}`, or null), `name_locked` and `demo_url`.
  - `StudioMovementPage` is `{data, page}`, where each `StudioMovement` carries `id`, `name`, `discipline_code`, `scope`, `archived`, `muscles`, `equipment` and `demo_url`.
- **Error mapping.**
  - `P0002` → `404`; `42501` → `403`; `22023`, `22P02` and `23514` → `422`, whose `errors[]` carry paths such as `/name`, `/discipline_code`, `/aliases`, `/equipment`, `/variant`, `/expected_revision` and `/changes`.
  - `23505` on `uidx_movements_organization_name` → `409 conflict` with `errors[0].code = name-taken` and path `/name`; any other `23505` is a bare `409 conflict`.
  - `55000` → `409 conflict` with `errors[0].code` `movement-in-use` or `movement-archived`.
  - `40001 stale-movement` → `409 stale-draft`; any other `40001` → `409 idempotency-in-progress` with `Retry-After: 1`. Anything else → `503`.
  - Before the database: a wrong `Origin` is `403`; an invalid identifier, filter, cursor or command header `400`; a body that is not JSON `415`, as is any body on the archival; a body outside the closed schema `422`.

**A client's profile, body and health (STUDIO-44..46).**

- **Studio.** A new tag, *Studio Client Profile*, groups `OP-IDN-018`, `-019`, `-020`, `-059` and `-060`, all `cookieAuth`. Each read declares `403` as `ScopeRequired` naming `required_scope`, except `OP-IDN-060`, which answers `404` for anything short of a shown photo. Lists carry `applied_scope` and keyset pages (`has_more`, `next_cursor`).
- **The image.** `OP-IDN-060` answers `image/jpeg` with `x-allfit-no-redirect`. `ClientBodyPhoto` has no `content_path`: Studio builds the documented path from the photo id.
- **Space.** `BodyPhoto` gains `shared_with` (`BodyPhotoShareSummary[]`). `OP-IDN-061` and `OP-IDN-062` take `Idempotency-Key` and `Command-Id`, and both answer `200` with the share, like `OP-PRV-006` and `-007`, not `204`.

**First program in a client invitation (STUDIO-16).** `ClientInvitationCreate` (`OP-REL-001`) takes an optional `ClientInvitationProgramRequest` `{program_version_id, starts_on, timezone}`, and `ClientInvitation` answers `program_proposal` (`ClientInvitationProgramProposal` or null). `ClientInvitationPresentation` adds `program_proposal` (`ClientInvitationProgramOffer` or null); `ClientInvitationDecisionCreate` adds optional `program_decision` and `timezone`; `ClientInvitationDecisionResult` adds `program_proposal` (`ClientInvitationProgramOutcome` or null: `invitation_intent_id`, `intent_status`, `assignment_id`, `unmaterialized_reason`). Every addition to a response is required and nullable; nothing existing changes. The identity routes keep their legacy error envelope, and a `422` from a program rule carries the field's JSON pointer in `error.detail`.

**The historical access case (STUDIO-54..56, HU-STUDIO-061..063).** Code branch `feat/historical-access-case`; its pull request and database deploy are pending.

- **Studio.** The seven operations above are under the new tag *Studio Historical Access* and use `cookieAuth` with the exact Studio `Origin`.
  - **Commands.** Opening and closing take `Idempotency-Key` (UUIDv4) and `Command-Id` (UUIDv7), and a retry answers with `Idempotent-Replay`.
  - **Reads.** The four reads require the header `X-Historical-Access-Case` (parameter `HistoricalAccessCaseHeader`); the closure takes the path parameter `HistoricalAccessCaseId`. Lists are keyset pages (`Page`: `has_more`, `next_cursor`), `limit` 1 to 100, default 25.
- **Schemas.**
  - `HistoricalAccessCaseCreate` is `{relationship_id, authorized_membership_id, purpose, case_reference, justification, duration_hours}`, closed. `purpose` is a `HistoricalAccessPurpose` (`service_dispute`, `legal_or_regulatory_obligation`, `customer_support_request`, `security_investigation`, `authorized_quality_review`). `case_reference` is 1 to 120 characters, `justification` 1 to 2000, and `duration_hours` 1 to 24.
  - `HistoricalAccessCase` carries:
    - `id`, `organization_id`, `relationship_id` and `cut_at`;
    - `person` (`HistoricalCasePerson`), and `authorized` and `opened_by` (`HistoricalCaseMember`: `membership_id` and names);
    - `purpose`, `case_reference` and `justification`;
    - `status`: `open`, `closed`, or `expired` for an open case past its hours;
    - `opened_at`, `expires_at` and `closed_at`;
    - `closed_reason` (`closed_by_manager`, `expired`, `grant_revoked`, `membership_ineligible`, or null) and `closed_by` (a member or null).
  - `HistoricalRelationship` is `{relationship {id, person, ended_at}, case, scopes[{code, version, frozen_at}]}`: only the frozen categories that stayed readable.
  - `FrozenExecutionSummary` is the session header with `origin` (`AuthorizedExecutionOrigin`) and `applied_scope`. `FrozenExecution` adds the shared result items (`ExecutionDetailSegment`, `-StrengthSet`, `-EnduranceLap`, `-IntervalResult`, `-RoundResult`, `-MobilityResult`). It has no observations, no planned session, no status or validation and no capture source.
  - `FrozenBodyProgressPage` is `{applied_scope, data, page}` with the existing `ClientBodyProgressRecord`.
- **Responses.**
  - `HistoricalAccessForbidden` is `403` with `forbidden` or `reauthentication-required`, on opening and on the relationship and session-list reads.
  - `HistoricalReadForbidden` is `403` with `reauthentication-required` or `scope-required`, on the session detail and body progress.
  - `reauthentication-required` is a new error code: «A recent sign-in is required». The client then goes to `GET /studio/v1/auth/start?reauthenticate=true`.
  - Every error answers `no-store` with `Vary: Origin`.
- **Identity.** `GET /studio/v1/auth/start` gains the query parameter `reauthenticate` (`OP-IDN-025`), and `StudioSession` gains the required, nullable `recent_authentication_expires_at` (`OP-IDN-027`); see §3.1.1.
- **Error mapping.**
  - **From the database:**
    - `AF401` → `403 reauthentication-required`;
    - `42501` → `403 forbidden`;
    - `P0002` → `404`;
    - `23505` and `P0004` → `409 conflict`;
    - `22023`, `22P02`, `23514` and `23503` → `422 validation-failed`;
    - `40001` → `409 idempotency-in-progress` with `Retry-After: 1`;
    - anything else → `503`.
  - **From a read's outcome:** a case that cannot be exercised, or a session that is not visible, is `404`. A missing frozen category is `403 scope-required`, naming `relationship_training` or `body_progress`.
  - **Before the database:** a wrong `Origin` is `403`. An invalid identifier, cursor or command header is `400`. A body that is not JSON is `415`, and a body outside the closed schema is `422`.
- **Not changed.** `OP-NUT-011` already declared an optional `X-Historical-Access-Case` (parameter `HistoricalAccessCase`) for frozen nutrition guidance. Neither that Studio route nor frozen nutrition is built in the API yet.
- **Changed by STUDIO-61..65.** The optional header and its `HistoricalAccessCase` parameter component are gone from `OP-NUT-011`. Frozen nutrition guidance is a route of its own, `GET /studio/v1/organizations/{organizationId}/historical-relationships/{relationshipId}/nutrition/goal-versions` (`listFrozenNutritionGoalVersions`). It requires `X-Historical-Access-Case`, like the other frozen reads. `credential-required` (403) joins the error catalog.

**The client card, today, search and her access log (STUDIO-74..77, ADR-047).** Pull request
allfitone#204, merged and deployed on 9 November 2026.

- **Search (`OP-REL-010`).** `listStudioOrganizationClients` gains the query parameter `q`
  (`minLength` 2, `maxLength` 200; 2 to 80 characters once spaces are collapsed, names only,
  without accents or case). `q` with `status=invited` is `422`. The cursor (version 3) is
  bound to the status and to the search; a version 2 cursor still resumes an unsearched page.
- **The card (`OP-REL-019`).** `getStudioClientCard`, tag *Studio Relationships*,
  `cookieAuth`, `200`, `400`, `401`, `403`, `404` and `503`.
  - `StudioClientCard` is a `oneOf` discriminated by `kind`: `StudioAttendedClientCard`
    (`person_id`, `display_name`, `relationship {id, started_at}`, `attendance {role,
    ends_on}`, `sections`, `withdrawn`) or `StudioFormerClientCard` (`person_id`, `reason`,
    `lost_at`).
  - `StudioClientCardSection` carries `scope_code`, `scope_version`, `access_level`,
    `granted_at` and `reads`, a list of `StudioClientCardRead`: the operation ids that read
    the category. `StudioClientCardWithdrawal` is `{scope_code, withdrawn_at}`.
  - `StudioClientLossReason` is `relationship_ended`, `assignment_ended` or
    `substitution_ended`.
- **Today (`OP-REL-020`).** `getStudioToday`, tag *Studio Relationships*, `cookieAuth`,
  the optional query parameter `timezone` (`IanaTimeZone`); `200`, `400`, `401`, `403`,
  `422` and `503`.
  - `StudioToday` is `{organization_id, generated_at, empty, notices, indicators}`. Each
    notice is optional, and an absent notice is one the caller cannot act on.
  - `indicators` (allfitone#286) is optional, because the API and the database ship apart,
    and so is each indicator in it: `StudioTodayTrainingAdherence` (`clients` and eight
    `weeks` of `week_starts_on`, `planned`, `logged`), `StudioTodayRelationshipChanges`
    (six `months` of `month`, `started`, `ended`) and `StudioTodayProfessionalLoad`
    (`count`, `unassigned` and at most twelve `items` of `membership_id`, `display_name`,
    `clients`). They carry no link: they are states, with nothing to resolve.
  - The notices are `StudioTodayInvitations` (clients and team), `StudioTodayRelationships`
    (unassigned and new), `StudioTodayTerminationRequests`, `StudioTodayTeam` and
    `StudioTodayTraining`, each with at most five items and a `StudioTodayLink` to the
    operation that resolves it.
- **Her access log (`OP-PRV-015`).** `listMyAccessEvents`, tag *Space Privacy*,
  `bearerAuth`, the parameters `Limit`, `Cursor` and `scope_code`; `200`, `400`, `401`, `403`
  and `503`.
  - `MyAccessEvent` carries `occurred_at`, `actor {kind, display_name}`, a nullable
    `organization {id, display_name}`, a nullable `attendance`, `access_mode` (`live`,
    `frozen`, `break_glass`, `support_metadata`), `scope_code`, `scope_version`, `resource`,
    `result` and `purpose`. It does not expose the event id.
  - The assistant is `actor {kind: assistant, display_name: null}`, and `purpose` says what it
    read for: `assistant_for_person` or `assistant_for_professional`. It is null for a read by
    a person. In `AccessEvent`, the auditor's, `actor_person_id` is null for the assistant.
  - `MyAccessEventPage` is `{data, page {has_more, next_cursor}}`.
- **Her Fitness ID (`OP-EXE-033`).** `getMyFitnessId`, tag *Space Execution*, `bearerAuth`, the
  required query `timezone`; `200`, `400`, `401` and `403`.
  - `SpaceFitnessId` carries `sessions {total, imported, recorded}`, a nullable `training_since`,
    a nullable `sessions_per_week`, `sets` and `marks`. It does not say who she is, which
    `GET /space/v1/me` answers.
  - `SpaceFitnessIdMark` carries `movement_id`, `name`, `first_kg`, `best_kg` and `sessions`.
    `movement_id` is null for an imported exercise with no movement, whose `name` is then the one
    its source gave it.
- **Studio's cancel reason (`OP-EXE-020`).** `ProposedCorrection.cancel_reason` is now
  `ProposedCorrectionCancelReason`: `target_changed`, `session_unavailable`,
  `relationship_terminated` or null. Space's `CorrectionProposal` keeps
  `CorrectionCancelReason`.
- **Error mapping.**
  - **Studio relationships:** `42501` → `403`; `P0002` → `404`; `22023`, `23514` and
    `22P02` → `422 validation-failed`; `P0004`, `23505` and `40001` → `409`; anything else,
    a missing function included, → `503`. A wrong `Origin` is `403`, and an invalid
    identifier or cursor `400`.
  - **Space privacy:** the route refuses a page, cursor or scope outside the contract with
    `400` before the database, so it declares only `400`, `401`, `403` and `503`. Behind it,
    the shared Space privacy mapping applies: `42501` → `403`, `P0002` → `404`, `22023` and
    `22P02` → `422`, anything else → `503`.

La lectura Studio posterior a la revocación reutiliza las operaciones GET correspondientes y, salvo la excepción de medios, responde `403 scope-required`; la revocación no crea operaciones adicionales. `OP-NUT-013` es la excepción cerrada: ante recurso inexistente o cualquier autorización no efectiva responde siempre el mismo `404` sin bytes para no revelar la existencia de la foto.

### 2.1 Gate AFO-39 pendiente del PR de código

AFO-39 aprueba para el próximo cambio contract-first estas rutas de Studio; aún
no forman parte de las 45 operaciones/41 paths del manifiesto ejecutable vigente
y no se declaran sincronizadas con el YAML o los tipos generados:

| Método y ruta | Operación | Request/headers | Respuesta mínima |
| --- | --- | --- | --- |
| `GET/PATCH /studio/v1/organizations/{organizationId}` | `OP-ORG-013/002` | `cookieAuth`; GET sin body; PATCH cerrado + `Origin` + headers de comando + `If-Match` | proyección cerrada con `revision_number` + ETag; sin responsible party/contacto |
| `POST /studio/v1/organizations/{organizationId}/sites` | `OP-ORG-003` | `cookieAuth` + `Origin` + sede cerrada + headers de comando | sede con revisión + ETag |
| `PATCH /studio/v1/organizations/{organizationId}/sites/{siteId}` | `OP-ORG-004` | `cookieAuth` + `Origin` + cambio cerrado + headers de comando + `If-Match` | sede con nueva revisión + ETag |
| `POST /studio/v1/organizations/{organizationId}/memberships/{membershipId}/roles` | `OP-ORG-007` | `cookieAuth` + `Origin` + `{role_code}` + headers de comando | rol y `valid_from` |
| `DELETE /studio/v1/organizations/{organizationId}/memberships/{membershipId}/roles/{roleCode}` | `OP-ORG-008` | `cookieAuth` + `Origin` + headers de comando; sin body | rol y `valid_to` |
| `POST /studio/v1/organizations/{organizationId}/memberships/{membershipId}/termination` | `OP-ORG-009` | `cookieAuth` + `Origin` + command headers; no body | terminated membership + `ended_at` |
| `POST /studio/v1/organizations/{organizationId}/me/membership/resignation` | `OP-ORG-010` | `cookieAuth` + `Origin` + command headers; no body | resigned membership + `ended_at` |
| `POST /studio/v1/organizations/{organizationId}/ownership-transfers` | `OP-ORG-011` | `cookieAuth` + `Origin` + `target_membership_id` + headers de comando | owner nuevo/anterior + `transferred_at` |
| `POST /studio/v1/organizations/{organizationId}/closure` | `OP-ORG-012` | `cookieAuth` + `Origin` + no body + command headers | `200 OrganizationClosure {organization_id, closed_at, relationships_terminated}`; `422` while a client subscription is not ended or the organization is not active; no partial state |

Cada operación declara objetos cerrados, errores comunes más `404` uniforme para
recurso ajeno/inexistente y `Cache-Control: no-store`; los comandos exigen ambos
headers de idempotencia. El PR BACK debe editar el OpenAPI canónico del
repositorio de código, validarlo, regenerar DTOs y manifiesto y actualizar los
conteos de este documento. Este cambio documental no edita YAML ni tipos
generados: hasta entonces estas filas son un gate aprobado, no evidencia de
implementación.

## 3. Reglas transversales cerradas

### 3.1 Identidad e idempotencia

Todo comando de dominio durable exige:

- `Idempotency-Key`: UUIDv4 nuevo por operación HTTP y reutilizado solo en sus reintentos;
- `Command-Id`: UUIDv7 durable creado con la intención de usuario;
- `Idempotent-Replay: true` cuando el servidor devuelve el resultado mínimo persistido de un replay.

En `OP-EXE-001` y `OP-EXE-004`, `Command-Id` también se convierte en `executed_session.id`. Guardar resultados y finalizar emplean `Command-Id` e `Idempotency-Key` propios.

Las operaciones técnicas `OP-IDN-025`, `OP-IDN-026` y `OP-IDN-028` no crean una intención durable del usuario y no usan esos headers. Su replay queda cerrado por `state`, unicidad de sesión, revocación e idempotencia de logout.

### 3.1.1 Sesión opaca de Studio

- `cookieAuth` usa `allfit_studio_session`, una cookie host-only de sesión, `HttpOnly`, `SameSite=Lax`, `Path=/studio/v1` y `Secure` en producción; no lleva `Max-Age`.
- La cookie contiene 256 bits aleatorios Base64URL. PostgreSQL guarda solo SHA-256; access y refresh tokens se cifran con AES-256-GCM y nonce aleatorio.
- El callback compara `state`, verifica issuer/superficie/`sub`/`sid`, crea o resuelve `ACCESS_ACCOUNT` y nunca crea `PERSON`.
- `StudioSession` expone únicamente el estado público y los nombres requeridos
  por la interfaz. El email verificado se cifra dentro de la sesión para decidir
  invitaciones y nunca se serializa en esta respuesta.
- `registration-incomplete` y `account-closed` forman parte del catálogo cerrado de errores. Una persona cerrada causa revocación local.
- **As implemented, a recent sign-in (STUDIO-54..56).** The callback stores the verified token's `auth_time` with the session (`identity.access_sessions.authenticated_at`), and `StudioSession.recent_authentication_expires_at` says until when that sign-in counts as recent: ten minutes, or null when the provider did not say. `GET /studio/v1/auth/start?reauthenticate=true` sends WorkOS `max_age=0` and forces a fresh sign-in. Only the historical access case needs it, to open and to read; PostgreSQL checks it on every such call.
- El refresh ocurre fuera de la transacción PostgreSQL; el token rotado se persiste por compare-and-swap. Un fallo transitorio no destruye una sesión todavía vigente.
- Logout exige `Origin` exacto, revoca localmente, borra la cookie y usa la URL alojada de WorkOS por `sid` con retorno a Studio. Es idempotente si la cookie falta o la sesión ya fue revocada. Un registro local de cierre nunca reactiva una cookie válida: `401` permite volver al acceso y `200`, `503` o un fallo de red mantienen el workspace desmontado hasta completar el cierre con `reason=recovery`.

### 3.2 Concurrencia

`OP-EXE-005`, `OP-EXE-006`, `OP-ORG-002` y `OP-ORG-004` exigen un
`If-Match` fuerte. Los formatos aprobados son:

```text
"execution:{executionId}:r{revision_number}"
"organization:{organizationId}:r{revision_number}"
"organization-site:{siteId}:r{revision_number}"
```

Falta del header → `428 precondition-required`. Revisión obsoleta → `409 stale-draft`. Cada escritura exitosa incrementa `revision_number` y devuelve el nuevo `ETag` fuerte.

### 3.3 Caché

- Mutaciones y errores: `Cache-Control: no-store`.
- Agenda personal: `private, max-age=0, must-revalidate`, con `ETag` y soporte de `If-None-Match`/`304`.
- Proyecciones personales autorizadas en Studio: `private, no-store`.
- Ninguna respuesta que dependa de consentimiento puede confirmarse desde una copia obsoleta.

### 3.4 Entrega de medios privados

Space entrega a la persona su medio mediante `NutritionMeal.photo: SignedMediaUrl`:

- HTTPS y método `GET`;
- expiración máxima de 300 segundos desde su emisión;
- `Cache-Control: private, no-store`;
- query string opaco que nunca se registra ni persiste;
- la URL no constituye autorización durable y no puede renovarse sin reevaluar identidad.

Studio nunca recibe esa URL. `AuthorizedNutritionMeal.photo` contiene `AuthenticatedMediaLink` hacia `OP-NUT-013`, que:

- exige bearer y reevalúa la fórmula profesional completa más `nutrition_intake/read` y `nutrition_media/read` en cada GET;
- registra `ACCESS_EVENT`, responde `private, no-store` y transmite internamente solo bytes saneados;
- no redirige ni expone `media_ref`, query firmada o URL de storage;
- responde el mismo `404` sin bytes ante inexistencia o cualquier autorización no efectiva;
- hace que un enlace obtenido antes de una revocación deje de servir contenido en la lectura inmediatamente posterior.

**As built (STUDIO-61..65), deviation.** `AuthorizedNutritionMeal`, `AuthenticatedMediaLink` and `NutritionGoalVersionPage` were removed from the contract. A Studio meal is `ClientNutritionMeal`, whose `has_photo` is said only when she also shares `nutrition_media`, and the client calls `OP-NUT-013` by its path. The rest of the list above holds, except that Studio authenticates with the session cookie (`cookieAuth`), not a bearer, and the photo is `image/jpeg` only.

**Body photos follow the same rule (STUDIO-45).** `OP-IDN-060` rechecks the attending coach, an `active` `body_progress` grant, a version that includes the photo and a live share with this relationship on every GET. It records the access, `allowed` or `denied`, before the object store is read, and streams the bytes with `private, no-store`, `inline` and `nosniff`. It is `cookieAuth` with Studio's `Origin`, not bearer: Studio fetches it with credentials and shows a blob.

## 4. Gate contract-first

Toda ruta registrada por Hono debe pertenecer a una de dos categorías mutuamente excluyentes:

1. operación estable de producto definida en `paths`, con `operationId` y `x-allfit-operation`;
2. excepción operacional o provisional declarada en `x-allfit-contract-gate.exclusions` y todavía presente en la implementación.

El manifiesto generado desde OpenAPI contiene ambas listas. CI enumera `createApp().routes`, rechaza una ruta implementada que no aparezca en ninguna y también rechaza una exclusión obsoleta cuya ruta ya no exista. La lista vigente contiene:

| Método y ruta | Clase | Ciclo de vida | Motivo |
| --- | --- | --- | --- |
| `GET /health` | Operacional | Permanente | Liveness pertenece al despliegue, no al contrato de producto. |
| `POST /webhooks/workos` | Operacional | Permanente | Entrega firmada del proveedor compartida por aplicaciones; no es API cliente. |

Las rutas `auth/start` y `auth/callback` dejaron de ser provisionales: junto con `session` y `auth/logout` constituyen el contrato estable de sesión Studio. Las únicas exclusiones vigentes son `/health` y el webhook firmado de WorkOS. Space Auth continúa fuera de esta rebanada hasta cerrar su propio contrato de sesión.

Una operación solo puede implementarse cuando:

1. existe en el YAML con `operationId` único;
2. declara exactamente un `x-allfit-operation` presente en la matriz;
3. tiene request, responses, errores, seguridad y caché explícitos;
4. sus ejemplos pasan contra los esquemas;
5. los DTOs generados coinciden con el artefacto publicado;
6. cualquier cambio incompatible incrementa la versión de la superficie afectada.

El YAML inicial reúne Space y Studio para validar el flujo de extremo a extremo. La separación futura en `space-v1.yaml`, `studio-v1.yaml`, `catalog-v1.yaml` y componentes compartidos es una transformación de empaquetado: no puede alterar los contratos sin revisión.

## 5. Verificaciones obligatorias

| Prueba | Demuestra |
| --- | --- |
| `T-API-01` | El archivo parsea como OpenAPI 3.1.0 y todas las referencias locales resuelven. |
| `T-API-02` | Cada `operationId` es único, cada operación declara un `x-allfit-operation` válido y toda ruta Hono está cubierta por OpenAPI o por una exclusión vigente; ninguna exclusión queda obsoleta. |
| `T-API-03` | Las cuarenta y cinco operaciones y cuarenta y una rutas estables del manifiesto vigente están presentes; no falta ningún paso ejecutable. |
| `T-API-04` | Requests, responses y ejemplos validan contra esquemas cerrados. |
| `T-API-05` | Todo comando exige `Idempotency-Key` y `Command-Id`; resultados/finalización exigen `If-Match`. |
| `T-API-06` | Cada operación y respuesta declara su política de caché; los errores nunca son cacheables. |
| `T-API-07` | La proyección Studio aplica field-set y no distingue datos redactados de datos no capturados. |
| `T-API-08` | Toda URL firmada es HTTPS, dura como máximo 300 segundos y no filtra su query a logs. |
| `T-API-09` | Los tipos TypeScript y el manifiesto de operaciones/exclusiones se regeneran de forma determinista y no difieren del OpenAPI publicado. |
| `T-API-10` | El flujo Studio valida `state`, issuer, superficie, `sub` y `sid`; la cookie no es persistente y ninguna respuesta expone credenciales o identificadores internos. |
| `T-API-11` | Refresh persiste el token rotado mediante compare-and-swap; logout exige origen exacto, revoca localmente y redirige al flujo alojado. La recuperación nunca monta el workspace y admite `reason=recovery` de forma idempotente. |
| `T-INV-API-01` | El token de staff solo aparece en el cuerpo de `POST`; no existe en path o query y resolver nunca devuelve contacto. |
| `T-INV-API-02` | Resolver, decidir, listar y revocar declaran CORS exacto, `no-store`, `no-referrer`, estados terminales indistinguibles y `429` con `Retry-After`. |
| `T-INV-API-03` | Decisión y revocación exigen ambos headers de comando; la decisión solo admite el email verificado exacto y sus DTOs no mezclan entidades de cliente. |
| `T-ORG-API-01` | El PR BACK añade `OP-ORG-007..010` con objetos cerrados, `cookieAuth`, `Origin` exacto y ambos headers de comando; ningún ejemplo usa bearer. |
| `T-ORG-API-02` | Membresía/rol de otro tenant y recurso inexistente producen el mismo `404`; owner/rol inválido no revelan IDs ajenos. |
| `T-ORG-API-03` | `OP-ORG-013` devuelve solo organización/sedes aprobadas, trata dirección domiciliaria como posible PII, incluye revisión/ETag y `private, no-store`, y omite responsible party/contacto. Registra sujeto organización con modo/recurso cerrados; otro tenant recibe `404` y un fallo de auditoría no retorna body. |

### 5.1 Verificaciones nutricionales

| Prueba | Demuestra |
| --- | --- |
| `T-NUT-API-01` | Existen exactamente `OP-NUT-001..013`, con `operationId` únicos y diez paths nuevos. |
| `T-NUT-API-02` | Todos los DTOs públicos de Nutrición y sus componentes tienen `additionalProperties:false`. |
| `T-NUT-API-03` | Crear comida exige `Command-Id`; replay no duplica comida, ítems o nutrientes. |
| `T-NUT-API-04` | PATCH exige ETag `"nutrition-meal:{id}:r{n}"`; obsoleto devuelve conflicto sin cambio parcial. |
| `T-NUT-API-05` | Foto acepta solo payload declarado, se sanea en servidor y nunca expone `media_ref`. |
| `T-NUT-API-06` | Meal/media redaction exige intake+media; media aislada no cambia filas, total o cursor. |
| `T-NUT-API-07` | Resúmenes abarcan máximo 31 días y omiten nutrientes no capturados sin convertir ausencia en cero. |
| `T-NUT-API-08` | Space acepta una meta sin `rationale`; el request Studio y toda respuesta `NutritionGoalVersion` de origen profesional exigen `rationale` no nulo, con contenido y máximo 2000 caracteres; la propuesta responde `proposed` y no cambia la activa antes de decisión. |
| `T-NUT-API-09` | Solo `accepted/rejected` son decisiones válidas y la respuesta identifica la versión activa resultante. |
| `T-NUT-API-10` | GET Studio aplica scopes live; header histórico selecciona exclusivamente la proyección frozen. |
| `T-NUT-API-11` | Frozen nunca serializa comidas, fotos, resúmenes, metas self, otra relación o post-corte. |
| `T-NUT-API-12` | La URL firmada Space usa HTTPS/GET y expira en máximo 300 s; Studio solo serializa un enlace API autenticado y todas las respuestas sensibles son `no-store`. |
| `T-NUT-API-13` | `OP-NUT-013` transmite un medio saneado sin redirect; el mismo enlace responde `404` sin bytes inmediatamente después de revocar intake o media y ante cualquier contexto profesional inválido. As built: `T-NUT-RLS-16` in `T-NUT-STUDIO-01`, and the uniform-404 cases of `nutrition/handlers/studio.test.ts`. |
| `T-NUT-API-14` | Toda `NutritionGoalVersion` incluye `author.kind` igual a `origin` y `author.person_id` UUID; self usa la persona del goal set y professional conserva el snapshot del autor también en live/frozen, sin nombres ni IDs internos de contexto. |

`T-NUT-API-01/02` son verificaciones globales de las trece operaciones y todos sus DTOs; no se repiten como trazas individuales salvo cuando una fila dependa de una regla más específica.

Estas verificaciones deben entrar en CI antes del primer handler. La validación documental de P1-01 no sustituye las pruebas de integración de Fase 6.

## 6. Resultado

Los tres P1 y los tres P2 de Nutrición dejan de ser bloqueos contractuales y el
ciclo de invitaciones de equipo queda contract-first dentro de Studio. La sesión
opaca conserva el email verificado solo del lado servidor; el token no aparece
en URLs de API y los tipos/manifiesto se regeneran desde el YAML. El inventario
vigente queda en 41 paths/45 operaciones con dos exclusiones operativas
auditables.
