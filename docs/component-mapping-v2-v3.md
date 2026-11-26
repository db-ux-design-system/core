# Sync Components v2 → v3

v3 status as of 2026-11-26 (source: knowledge database in `core-web`, components on `core-web` main).

## v3 Status Legend

| Status     | Meaning                               |
| ---------- | ------------------------------------- |
| ✅ Stable  | Production-ready                      |
| 🛠️ Beta    | Available, but still in development   |
| 🧪 Concept | Exists in design, not yet implemented |
| 📋 Backlog | Planned, not yet in development       |
| ❌ Removed | No v3 counterpart planned             |

## Component Mapping

| v2 Name                | v2 Img | v3 Name                            | v3 Status           | Notes                                     | v3 Img |
| ---------------------- | ------ | ---------------------------------- | ------------------- | ----------------------------------------- | ------ |
| `db-overflow-menu`     |        | `DBButton` + `DBPopover`+ `DBList` | ✅ Stable / 🛠️ Beta / 🧪 Concept | → Template                                |        |
| `db-brand`             |        | `DBControlPanel`                   | 🛠️ Beta             | integrated in DBControlPanel              |        |
| `db-logo`              |        | `DBControlPanel`                   | 🛠️ Beta             | integrated in DBControlPanel              |        |
| `db-breadcrumb`        |        | `DBBreadcrumb`                     | 🛠️ Beta             |                                           |        |
| `db-footer`            |        | `DBFooter`                         | 🛠️ Beta             |                                           |        |
| `db-headline`          |        | `DBHeading`                        | 🛠️ Beta             |                                           |        |
| `db-pagination`        |        | `DBPagination`                     | 🛠️ Beta             |                                           |        |
| `db-table`             |        | `DBTable`                          | 🛠️ Beta             |                                           |        |
| `db-progress`          |        | `DBLoadingIndicator`               | 🛠️ Beta             | covered by DBLoadingIndicator             |        |
| `db-accordion`         |        | `DBAccordion`                      | 🛠️ Beta             |                                           |        |
| `db-card`              |        | `DBCard`                           | 🛠️ Beta             |                                           |        |
| `db-cards`             |        | `DBCard` + `DBStack`               | 🛠️ Beta             |                                           |        |
| `db-chip`              |        | `DBTag`                            | 🛠️ Beta             |                                           |        |
| `db-header`            |        | `DBHeader`                         | 🛠️ Beta             |                                           |        |
| `db-mainnavigation`    |        | `DBNavigation`                     | 🛠️ Beta             | → DBShell / DBControlPanel / DBNavigation |        |
| `db-metanavigation`    |        | `DBNavigation`                     | 🛠️ Beta             | → DBShell / DBControlPanel / DBNavigation |        |
| `db-tab`               |        | `DBTabs`                           | 🛠️ Beta             |                                           |        |
| `db-tab-bar`           |        | `DBTabs`                           | 🛠️ Beta             |                                           |        |
| `db-tag`               |        | `DBTag`                            | 🛠️ Beta             |                                           |        |
| `db-dropdown`          |        | `DBButton` + `DBPopover`+ `DBList` | 🛠️ Beta             | → Template                                |        |
| `db-sidenavi`          |        | `DBDrawer` + `DBNavigation`        | ✅ Stable / 🛠️ Beta  | → DBShell / DBControlPanel / DBNavigation |        |
| `db-page`              |        | `DBPage`                           | ✅ Stable            | → DBShell / DBControlPanel / DBNavigation |        |
| `db-button`            |        | `DBButton`                         | ✅ Stable            |                                           |        |
| `db-checkbox`          |        | `DBCheckbox`                       | ✅ Stable            |                                           |        |
| `db-input`             |        | `DBInput`                          | ✅ Stable            |                                           |        |
| `db-link`              |        | `DBLink`                           | ✅ Stable            |                                           |        |
| `db-linklist`          |        | `DBLink` + `DBStack`               | ✅ Stable            |                                           |        |
| `db-notification`      |        | `DBNotification`                   | ✅ Stable            |                                           |        |
| `db-radio`             |        | `DBRadio`                          | ✅ Stable            |                                           |        |
| `db-select`            |        | `DBSelect`                         | ✅ Stable            |                                           |        |
| `db-textarea`          |        | `DBTextarea`                       | ✅ Stable            |                                           |        |
| `db-toggle`            |        | `DBSwitch`                         | ✅ Stable            |                                           |        |
| `db-icon`              |        | `DBIcon`                           | ✅ Stable            | Part of Foundations                       |        |
| `db-image`             |        |                                    | ❌ Removed           | native HTML                               |        |
| `db-language-switcher` |        |                                    | 📋 Backlog           |                                           |        |
