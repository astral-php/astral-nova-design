# Astral Nova Design

[![PHP](https://img.shields.io/badge/PHP-8.3%2B-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![Version](https://img.shields.io/badge/version-1.5.0-blue)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Tests](https://img.shields.io/badge/tests-n%2Fa%20metapackage-lightgrey)](./composer.json)

Méta-package Composer : point d’entrée unique pour la stack UI **Nova Design** (baseline **Nova CSS 1.8**).

Il ne contient pas de code. Il `require` les trois artefacts alignés :

| Package | Contrainte | Rôle |
|---------|------------|------|
| `astral-php/astral-nova-css` | **`^1.8`** | Design system CSS / JS + Apple / Fluent 2 / Material 3 + motion opt-in |
| `astral-php/astral-nova-icons` | `^1.0` | Sprite SVG + tailles |
| `astral-php/astral-template-nova` | **`^1.3`** | Layouts et partials PHP |

## Installation (apps)

```bash
composer require astral-php/astral-nova-design:^1.5
```

Puis publier les builds vers le webroot, typiquement :

```text
public/assets/nova/   ← nova.css, JS, icons…
public/assets/app/    ← branding et CSS locaux
```

Référence app : `astral-starter` (`composer nova:publish`).

Contrats CSS : `astral-nova-css` → `docs/v1.6/` (motion / direction) · `docs/v1.5/FREEZE.md` · `NAMING.md`.

## Développement local (path)

```json
"repositories": [
  { "type": "path", "url": "../components-astral/astral-nova-design", "options": { "symlink": true } },
  { "type": "path", "url": "../components-astral/astral-nova-css", "options": { "symlink": true } },
  { "type": "path", "url": "../components-astral/astral-nova-icons", "options": { "symlink": true } },
  { "type": "path", "url": "../components-astral/astral-template-nova", "options": { "symlink": true } }
]
```

## Hors périmètre

- Fusion du code des 3 packages — artefacts séparés maintenus.
- `astral-php/astral-template` (Tailwind) — lignée distincte.
- Motion / Vite v1.6 — bac infos, pas encore dans ce meta.

## Licence

MIT. Voir [LICENSE](LICENSE).
