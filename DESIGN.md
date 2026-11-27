# DESIGN.md

Direction : **Layout** (niveau L0, greenfield). Interface produit, densité par défaut, mobile d'abord.

## Grille

- 12 colonnes
- Gouttière : 16 px en mobile, 24 px à partir de `lg`
- Unité de base : 8 px (4 px pour les ajustements fins)

## Espacement

| Token | px | Usage |
|---|---|---|
| `xs` | 6 | icône ↔ texte |
| `sm` | 8 | éléments liés (label ↔ champ) |
| `md` | 16 | padding de carte, gouttière mobile |
| `lg` | 24 | séparation de groupes |
| `xl` | 32 | séparation de sections |
| `2xl` | 48 | marges de page |
| `3xl` | 64 | grandes sections |

Note : `xs` = 6 px sort de la grille de base de 4 px et n'est qu'à 2 px de `sm`. À surveiller si les deux deviennent indiscernables.

### Patterns
- Inset : `md` dans les cartes
- Stack : `sm` dans un groupe, `lg` entre groupes
- Inline : `sm` entre boutons ou badges

## Points de rupture (mobile d'abord)

| Nom | px | Remarque |
|---|---|---|
| `sm` | 480 | grand téléphone |
| `md` | 768 | tablette portrait, 2 colonnes |
| `lg` | 1024 | desktop, sidebar visible |
| `xl` | 1280 | largeur de contenu confortable |
| `2xl` | 1440 | largeur de contenu plafonnée |

## Densité

| Mode | Facteur | `xs` | `md` |
|---|---|---|---|
| Compact | 0,75× | 4,5 px | 12 px |
| Par défaut | 1× | 6 px | 16 px |
| Aéré | 1,25× | 7,5 px | 20 px |

## Composition

Sidebar + contenu principal : navigation en bas ou en tiroir en mobile, sidebar fixe à partir de `lg`.

## Anti-patterns

- Valeurs d'espacement hors échelle
- Gouttières qui changent d'une page à l'autre
- Cibles tactiles de moins de 44 px en mobile
