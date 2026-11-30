# Revisió pendent: memòria vs `docs/`

Review of 2026-11-26. `docs/` (decisions > domain-model > use-cases) is the source of truth; nothing here has been fixed yet. Tick items as they are resolved.

## 1. Architecture and platform
- [ ] The real architecture is never described: mobile app (React Native + Expo) + separate computer-first web admin panel (React + Vite) + Django/DRF backend + PostgreSQL + Docker Compose + REST API (D1, D21). `context.md` still says "aplicació web".
- [ ] Software resources r1–r7 (`L2/seccions/02-Estimacions-i-Gantt.tex:29-43`) miss Python/Django, PostgreSQL, Docker, the admin panel, Gmail SMTP. r4 says "GitHub Copilot Education": if Claude Code is used, update resources, generic costs (0 €) and environmental impact.
- [ ] Administrador: memoria = a user with permissions, generalization of Cap. Docs = the single superuser (env vars, separate panel, hidden role in every unit, never a participant, no name) (D14, D37, D46, D47, D49).

## 2. Conceptual model (`Final/visuals/conceptual.png`)
- [ ] Curs: `nom`, `dataInici`, `dataFi`, `crear(nom, dataInici, dataFi)` → only `anyInici`, derived name, 4 states (D26, D33).
- [ ] Rol: `crear(nom, …)` → roles have no name/description (D16).
- [ ] Usuari: missing `estat` (pendent_activacio/actiu/desactivat) and email as identifier (D50, D52).
- [ ] InfantJove: missing `anyNaixement`; "pertany Branca 1" → `AssignacioBranca` (child, course, branca), at most one per course, optional (D35, D36).
- [ ] Activitat: missing creator role and organizer roles (D68); "organitza 1..*" → one fixed organizing unit + organizer roles.
- [ ] `Pressupost.importGlobal` and `definirImport` use `float` → Decimal (D10).
- [ ] Placeholders left: `+ field: type` (AssignacióPressupostaria → `importAssignat`, Branca), `+ method(type): type` (InfantJove).
- [ ] `TipusUnitat` values not shown (branca/equip/comissio, D34); the 5 brancas are created automatically with the course (D22), but CU1's flow has the admin defining them.

## 3. Use cases and sequence diagrams (`Final/seccions/01-Solucio-proposada.tex`)
- [ ] CU1.1 (text ~line 469 and CU1.1.png): course creation blocked if an active course exists → several courses allowed, new ones start `en_preparacio`, the one-active limit is on state change (D26). Diagram also uses `introduirDadesCurs(nom, dataInici, dataFi)` and `assignarRol(nomRol, descripcio, …)`.
- [ ] CU2: missing account creation from email, activation link, account states, admin never sets a password (D19, D51, D52). "Permisos" contradicts D3 (no permission entity).
- [ ] CU7 text: "selecciona les unitats organitzatives que participen" → only brancas (children all or none) + users directly + organizer roles (D61, D68, D70). Alt 5A ("si no és obligatori") is answered: zero participants allowed.
- [ ] CU7.1–7.3 diagrams: create then assign one by one → single atomic request, all or nothing (D59 explicitly replaces "the rest proceed"). Access by role and course state (D60, D69) not described.

## 4. Planning and scope (L2)
- [ ] ACT4 (`L2/seccions/01-Descripcio-de-les-tasques.tex:83`): automatic assignment of children *and caps* + individual add/remove of children → D70: a branca's children all or none, caps picked by hand.
- [ ] ACT5 / RF05: attendance for caps → only children have `Participació`/attendance (D6); the Final's own model text agrees with D6 (internal contradiction).
- [ ] ACC2 and INT2 (line ~125): course closure exports to Drive and *deletes* data → several courses kept, `tancat` readable (D26, D27); P4 still open.
- [ ] Work not in the plan: admin web panel, email activation, design system, e2e suites. No deviation/follow-up section. ECO1 (budget) was done before activities (Gantt order reversed).
- [ ] Final cover says 12 Dec 2026, but the Gantt runs into January with DC4 (defence) last.

## 5. Sustainability and positioning (L3)
- [ ] Economic (`L3/seccions/02-Informe-de-sostenibilitat.tex:13`) and social (line ~33) dimensions say the app *replaces* ComptaCau → it complements it (D12, out of scope); also contradicts L1's own objectives.
- [ ] Google Drive is a full requirement (RF09, RNF05, INT1 25 h) → lowest priority / future in docs (D12).

## 6. Open in docs, stated as fact in the memoria
- [ ] Movements tied to an activity (CU5, model) vs also general movements (ECO2/ECO3) → P13 open.
- [ ] Justificant cardinality and file storage → P8, P9 open.

## 7. Stale points inside `docs/` (fix before using them to update the memoria)
- [ ] `use-cases.md` CU1: course created with "name, start, end" (contradicts D33).
- [ ] `use-cases.md` CU7: cites P11 as open (answered by D61).
- [ ] `use-cases.md` RF05: "children and caps" (contradicts D6).
- [ ] `implementation-status.md` CU2: "forced username/password change at first login" (replaced by D51); "Suggested next steps: CU3" outdated.
- [ ] `domain-model.md`: course can be renamed, but D33 derives its name from the start year.
- [ ] `docs/CLAUDE.md`: "the original TFG report is NOT available" — it now is (`memoria-tfg/`).
- [ ] `decisions.md` D24: "Not enforced in code yet (no normal-user endpoints)" — stale since the activities API enforces it (D60).
- [ ] `implementation-status.md` CU3: "Partial" with no hint of what is missing; the design chapter treats RF03 as built (no `\pendent` mark). Say what is missing or drop "Partial".

## 8. Minor slips inside the memoria
- [ ] Contingencies (`L3/seccions/01-Gestio-economica.tex:~305`): "la suma … és de 13.889,18" → 13.996,83 (the 2.099,52 € result is right).
- [ ] Final intro refers to sections 9.2–9.6, "Perfils d'usuari" and "Valor aportat", which don't exist.
- [x] Final structure: `02-Disseny.tex` written (first full draft, 2026-11-26; open points in section 10).
- [ ] No implementation or testing chapter yet (test counts and the e2e suites were left out of the design chapter on purpose).
- [ ] Chapter order differs from the example TFG (there: Solució proposada = 7, Disseny = 8, before planning/economics); decide the final order and fix section references.

## 9. Review marks in the text (intermediate delivery for the tutor's feedback)
The memoria is delivered in stages for feedback, so the design chapter describes the full planned solution and marks what isn't built. Macros in `latex/preamble.tex`:
- `\pendent{...}` (orange, "[Pendent: ...]"): in the planned scope, not built yet. Each must become the real description once built, and none may remain at the final delivery. Every use is printed in `main.log` as `PENDENT: linia N` (`grep PENDENT main.log`), or find them with `grep -rn '\\pendent{' lliuraments/`. Figures can't use the macro: their pending parts are drawn dashed in the `pendent` colour and carry a `% PENDENT:` comment, so search `grep -rn 'PENDENT' lliuraments/` too.
- `\futur{...}` (grey italic, "[Extensió futura: ...]"): a real future extension, not planned for the final delivery. Used for: Google Drive (RF09, RNF05; D12), password recovery and change (P22), opening the activation link in the app (P24), importing children from Àrea Famílies; Google Forms and OCR are mentioned as future in the text.
- [ ] Remove the paragraph about intermediate delivery in `Final/seccions/02-Disseny.tex` §"Visió general" (it holds one example `\pendent` and one `\futur`) for the final delivery.
- [ ] Classification of each mark (pending vs future) is a proposal from 2026-11-26: confirm with the tutor's feedback.
- [ ] Production deployment (P23): the panel's public address and the sender are marked `\pendent` in §"Servei de correu electrònic"; deploying the backend on a server is not described or marked yet. Decide.

## 10. Design chapter (`Final/seccions/02-Disseny.tex`): points to confirm
First full draft finished 2026-11-26, then a consistency pass: general → specific order (10.1–10.3 overview, 10.4–10.7 detail), each technology explained once (main stack in 10.2; Expo Router in 10.6.1; React Router and TanStack Query in 10.6.2; token storage in 10.6; STARTTLS in 10.7.1), each topic in one place (endpoint groups 10.5.2; activation, passwords and the admin's hidden roles 10.5.3; startup and participation sync 10.5.4; Drive reliability 10.7.2).
- [ ] Rationales written by Claude, not recorded in `docs/` (keep, change or cut): two clients because caps work from the phone and the admin needs long forms on a computer (10.2); business rules in a services layer for reuse and testing (10.5.1); `PUT` refused because it needs the whole resource (10.5.2); per-item errors so the client shows them all at once (10.5.2).
- [ ] Pending vs future choices to confirm: password recovery marked future (D53 says "in the future"; without it the admin must step in); RF03 left unmarked (see section 7).
- [ ] Length: 15 pages (printed pp. 56–70), the top of the 12–15 target. Turning `\pendent` marks into real descriptions will add text, so trim when they are built.
- [ ] Layout to recheck at the end: figure 12 splits the first paragraph of 10.2, and table 15 splits the last paragraph of 10.5.3 (LaTeX float placement).
- [ ] Remove the `% COPILOT-DRAFT` first line once reviewed.
