# Movune design principles

## Purpose and consolidated direction

These principles began during the FisioFlow exploration and continue under the official Movune name. They describe a public UX/UI direction, not implemented screens or production behavior.

[Visual Direction v2](./visual-direction.pdf) is the latest consolidated visual reference. It complements [brand foundations](./brand-foundations.md) and supersedes earlier visual exploration where the two conflict, without changing approved brand tokens.

Movune should be **calm at rest, fast in interaction and soft in form**. Its visual language combines minimalism, soft geometry, functional density and contextual motion. The product should feel organized and trustworthy without becoming cold, hospital-like, overly corporate or a generic SaaS template: soft but not childish, precise but not rigid, dense but not heavy.

## Nine official principles

1. **Calm at rest.** The base is quiet; visual attention is earned by priority, not distributed everywhere.
2. **Fast in interaction.** Controls respond promptly, and contextual actions appear where work happens.
3. **Soft in form.** Containers and controls use approachable geometry without turning every element into a capsule.
4. **Soft geometry, precise structure.** Rounded form supports clear hierarchy, alignment and scanning rather than replacing them.
5. **Teal is punctuation, not paint.** Teal guides action, focus, selection and progress while neutral surfaces dominate.
6. **Information in layers.** Reveal only the depth needed for the current task: Inline → Popover → Drawer → Page.
7. **Motion has cause and effect.** Every transition explains state, hierarchy, location or consequence.
8. **Operation before ornament.** Dashboard, Agenda, patient, clinical and financial experiences support real decisions and tasks before decoration.
9. **Mobile is a task, not a shrink.** Prioritize the current action and context instead of proportionally reducing desktop.

## Contextual and adaptive experience

The experience is composed from effective context:

```text
organization
+ selected clinic / unit
+ enabled modules and integrations
+ permissions
+ responsibilities
+ personal preferences
```

Shared Core is an architectural boundary and must not appear as a visual module named **Core**. Authorized shared areas such as Dashboard, Agenda, Patients and Finance appear directly. Modules and integrations that are not contracted, not enabled for the selected clinic or unit, or not authorized for the user must not appear as disabled operational navigation.

A shared surface may adapt hierarchy, content and actions to the user's responsibility and permission. The experience should compose relevant blocks and actions rather than create an entirely separate product or Dashboard for every role. When only one specialty module is active, users should reach its areas without an unnecessary module-selection layer.

## Visual foundation

Neutral canvas and surfaces should dominate in light and dark themes; dark mode must not use absolute black. Teal is reserved for meaningful emphasis rather than tinting the whole interface.

Containers and controls may be rounded, but internal rows, fields and content blocks should remain clear, linear and scannable. Surfaces represent real semantic groups. Avoid a cascade of card inside card inside badge, and do not add elevation or containers where spacing and hierarchy are sufficient.

Operational density is medium: more breathable than an extremely dense tool, but efficient enough for an active clinic. There is no universal maximum content width. Dashboard, Agenda, Patients, the clinical workspace and Finance may each require different widths and density according to their task.

Manrope and Inter remain governed by brand foundations. This document does not redefine their roles, color values, symbol direction or other brand tokens. Institutional color remains separate from semantic status and specialty tokens.

## Navigation and controls

A compactable desktop sidebar remains appropriate for operational navigation. It should integrate with the canvas, use a soft surface for selection and accommodate shared areas and specialty modules without deep nesting.

When multiple specialty modules are enabled and authorized, entering a module may open a simple contextual level with an explicit return and only relevant destinations. With one active module, its destinations may appear directly. Navigation must follow the selected clinic or unit, enabled modules and effective permission; absent modules must not appear as locked options.

Compact navigation must not depend on hover. It requires an explicit compact/expand control, accessible names and tooltips. Hover can provide supplementary context but cannot be the only path to understanding or access.

Primary actions use solid institutional teal. Secondary actions use neutral treatment and a border. Ghost actions appear when relevant instead of occupying a permanent container. Complexity should emerge progressively rather than as many persistent actions on every row.

Badges combine color with text, icon, shape or another marker. Controls must preserve visible focus, accessible names and clear interactive states.

## Interaction layers

Use the smallest layer that preserves context and supports the task:

```text
Inline → Popover → Drawer → Page
```

- **Inline** supports a trivial, low-risk change in place.
- **Popover** supports quick consultation or a short contextual action.
- **Drawer** preserves the current workspace while revealing additional context or a contained task.
- **Page** supports complete clinical, financial or deeper configuration work.

Drawers are not universal substitutes for dedicated pages. Dialogs remain appropriate for decisions involving risk, impact or scope. The chosen layer should minimize unnecessary navigation without compressing complex work into an inadequate surface.

## Motion and response

Motion should explain cause, effect, hierarchy or location. Hover responses and simple controls should feel fast and discreet; popovers and dropdowns may use short transitions; drawers and modals may communicate spatial movement.

Motion must remain interruptible, must not block input and must have an equivalent reduced-motion behavior. Prohibit bounce effects, tilted cards, cursor glow, animated gradients, floating objects and purely decorative animation.

## Priority product surfaces

The following principles reinforce already planned surfaces without adding product scope:

- **Dashboard** prioritizes today's operation and next actions. KPI cards are never mandatory decoration.
- **Agenda** is the primary interaction workspace and should preserve context across local actions, conflicts and contextual creation.
- **Patient workspace** should represent a living entity through relevant information, history and authorized actions rather than feel like a static form.
- **Clinical workspace** prioritizes focused reading, writing and feedback appropriate to care work.
- **Finance** favors clear data and tables, with contextual detail when needed, rather than stacked summary cards.

No single layout width or density should be forced across these different tasks.

## Information hierarchy and Dashboard

Dashboard and other shared surfaces emphasize priorities and next actions rather than decorative metrics. Their composition may differ for a physiotherapist, reception staff, an administrator or another authorized user without becoming rigid role-specific clones.

Clinical, financial and administrative information appears only when pertinent and permitted. Cards, lists, tasks and quick actions should explain value, context and consequence. Charts are appropriate only for meaningful comparisons or trends and require an accessible alternative. No metric or visualization may expose data outside effective access.

## Agenda semantics

Agenda should remain readable under operational density and reflect the distinct structures of physiotherapy and Pilates occurrences without defining new clinical rules.

- appointment status and service type are independent semantic signals;
- one color must not communicate both status and specialty;
- text, shape, icon or marker reinforces meaning beyond color;
- physiotherapy and Pilates occurrences may differ visually because their operational structures differ;
- collective events communicate class, occupancy and participants when relevant;
- conflicts, cancellations, availability and pending states remain clear without overwhelming the grid;
- cancelled events leave the operational view but remain available in authorized history and context.

Professional, room, resource, clinic or unit and module context should be visible when relevant to a decision. Detail should be revealed in context rather than placed indiscriminately on every event.

## Configuration and preferences

Configuration and preference surfaces preserve their ownership:

| Context | Examples |
| --- | --- |
| Organization / clinic / unit | authorized policies and shared operational configuration |
| Module within a clinic / unit | scheduling, classes, capacity, cancellation, replacement and module-specific rules |
| Integrations | authorized connection, behavior and automation settings |
| User | theme, language, text size and permitted view or notification preferences |

Sensible defaults should allow a clinic to begin without lengthy setup. Advanced configuration appears progressively where its effect is understandable. Changes that affect data, users, modules or operation explain their consequences and request confirmation proportional to risk.

Personal preferences must not change shared operational policies, and configuration must remain unavailable without permission. Movune supports light and dark themes, language selection and adjustable text size. These personal appearance and language preferences belong in a compact modal reached from the account control, rather than a full settings screen. Theme selection uses icon-only controls; system theme is not an available option. The enlarged-text option must be meaningfully larger than the default, not merely decorative. Density is not a required preference and may be reconsidered only if future validation shows a real need.

## Integrations, notifications and feedback

Integrations are optional and must not block a local action that has completed. Where applicable, the interface distinguishes **saved**, **requested**, **processing**, **completed** and **failed**. External status remains separate from the local domain result, and recoverable failures offer a safe next step.

Notifications and messages respect effective permission and do not reveal sensitive clinical or financial information. Clinic rules may establish critical operational alerts, while users adjust only their permitted notification preferences.

Toasts may confirm immediate outcomes but do not replace persistent pending states, inline validation or tasks requiring follow-up. Feedback preserves four explicit meanings: **success**, **error**, **warning** and **information**, combining clear language with iconography or shape rather than relying on color alone.

## Responsive and mobile direction

Mobile remains task-first, not a compressed desktop or a separate native product. Responsive web should provide a compact header with clear context, priority navigation for frequent destinations, predictable access to other authorized contexts, single-column forms, filters in drawers, full-screen complex tasks when needed, adequate touch targets and safe-area support.

Permissions, meaning, history and consequences remain consistent across devices. Desktop may support greater operational density, while tablet and mobile reorganize layers and content priority. Future Android or iOS work is post-validation and is not part of the current implementation.

## Accessibility and resilience

WCAG 2.2 AA remains the accessibility reference. Preserve sufficient contrast, visible focus, logical keyboard navigation, screen-reader semantics, persistent labels, accessible icon names, text enlargement without functional loss, non-color meaning, adequate touch targets, managed modal focus, predictable overlay dismissal and reduced-motion support.

Operational reading must not depend on unnecessarily small type. Default typography should keep primary values, form inputs, buttons and essential Agenda or table information comfortably legible; supporting metadata must retain adequate contrast and spacing rather than being reduced solely to create hierarchy. Enlarged text must preserve access to actions and meaning across cards, tables, calendars, drawers, dialogs and responsive layouts, without clipping, overlap or forced horizontal loss.

Entered data should survive validation and recoverable failures. Disabled, read-only, loading, empty, success, warning and error states must be visually and semantically distinct. A disabled control must not substitute for hiding content or actions the user is not authorized to know exist.

## Design constraints

- Do not expose Shared Core as a visual module.
- Do not make navigation or critical understanding depend exclusively on hover, animation, gesture or color.
- Do not display unavailable modules or integrations as disabled operational items.
- Do not copy the visual identity of external references; retain only consolidated interaction lessons.
- Do not create a rigid interface for every role when contextual composition is sufficient.
- Do not turn visual direction into new clinical or product rules.
- Do not alter approved brand tokens or claim planned surfaces, integrations, native applications or production behavior are implemented.
