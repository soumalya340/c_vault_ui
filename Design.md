# cVault Interface Design

This document describes the interface currently implemented in the UI. Use the
tokens and components named here when extending it. The implementation in
`app/globals.css`, `app/components/ui-classes.ts`, and the route components is
the source of truth if a detail changes.

## Product and visual direction

cVault is a Solana token fund interface. Investors discover vaults, inspect a
basket, deposit USDC, follow their positions, and redeem. Managers create and
operate vaults. The public interface presents these actions as a dark financial
workspace: near-black surfaces, restrained rules, large direct headlines, and
lime emphasis for the next action. On-chain addresses and transaction details
remain readable and explicit.

The current public voice is **“Own the basket, not the bag.”** Supporting copy
uses short, concrete sentences such as “Deposit once. Own the fund. Exit on your
terms.” Avoid the old banknote, devnet specimen, and bearer-certificate framing
on public pages.

## Color and surfaces

Theme tokens are defined in `app/globals.css` and exposed through `@theme
inline`. The app sets `color-scheme: dark` and renders the `dark` class at the
root. There is currently no light theme.

| Token | Current value | Use |
| --- | --- | --- |
| `--background` | `#0A0A0B` | Page and main panel background |
| `--bg-elevated` | `#0D0D0F` | Ticker and inset output surfaces |
| `--foreground` | `#FAFAFA` | Primary text |
| `--accent`, `--primary`, `--moss` | `#C8FF3D` | Primary actions, active navigation, key figures |
| `--position` | `#B78CFF` | Position-related emphasis |
| `--destructive` | `#FF6B4D` | Errors and negative movement |
| `--muted-foreground` | `#A6A6AC` | Supporting copy |
| `--text-dim`, `--text-faint`, `--text-ghost` | `#8A8A90`, `#7A7A80`, `#6E6E74` | Successively quieter labels and metadata |
| `--border`, `--border-strong` | white at 7% and 12% | Dividers and panel outlines |

Most depth comes from these two dark surfaces and fine borders. The home and
shared console heroes add a subtle lime radial wash, vertical ruled lines, and
a slow scan line. These effects are decorative and must not reduce text
legibility. Asset charts and allocation marks use the chart palette defined
in `globals.css`; those colors convey categories, not transaction status.

Some older components still use `--seal`, `.cert-frame`, `.microprint`, or
`.stamp`. Those names are retained for compatibility; `--seal` currently maps
to lime and `.cert-frame` is a simple bordered dark surface. Do not use the
old light certificate rules as a model for new public UI.

## Typography

`app/layout.tsx` loads Inter, IBM Plex Mono, and Saira Extra Condensed. The
current Tailwind `font-sans`, `font-display`, and `font-heading` aliases all
resolve to Inter. `font-mono` resolves to IBM Plex Mono. Saira is loaded but is
not the default display face.

- Use Inter for headlines, buttons, body copy, and form values. Heroes use
  large semibold text with tight tracking; supporting paragraphs stay smaller
  and muted.
- Use Plex Mono for addresses, network and status labels, small uppercase
  eyebrows, table metadata, and transaction output.
- Use tabular numerals where values align in rows. Keep full addresses
  available through the relevant detail view or title even when the visual
  label is shortened.
- Preserve the current contrast hierarchy: bright primary text, quieter
  explanatory text, and lime only where emphasis helps scanning or action.

## Page structure and navigation

The public app lives under `app/(console)` and shares `SiteNav` and the
network-aware layout. The sticky navigation contains the cVault wordmark,
Discover, Create, Portfolio, a Docs placeholder, cluster status, and the
wallet control. On small screens the section links move to a scrollable row.
Vault detail pages use a Discover breadcrumb in place of the section links.

| Route | Primary purpose |
| --- | --- |
| `/` | Landing hero, product steps, summary metrics, and network footer |
| `/discover` | Search, filter, and sort live vaults |
| `/discover/[vaultAddress]` | Inspect one vault and its investor actions |
| `/create` | Create a fund and access vault creation operations |
| `/portfolio` | Wallet vaults and positions |
| `/manage/[vaultAddress]` | Manager controls for a vault |
| `/admin` | Separate wallet-gated operator workspace |

The landing page is centered and editorial. Operations pages use the shared
`ConsoleHero`: a left-aligned, two-tone heading with small outlined chips and
a right-hand description separated by a rule at wide widths. Lists, metrics,
and controls sit below in bordered sections. `ConsoleFooterBar` shows the
program, vault, and selected network where those values are relevant.

The console supports `mainnet` and `localhost`. Localhost is offered only when
the site itself runs on a local origin. Network choice drives wallet and RPC
providers as well as data queries; do not label localhost as devnet.

## Components and interaction

Reusable control classes are in `app/components/ui-classes.ts`:

- `btnPrimaryClass`: lime, rounded primary action with dark text.
- `btnSecondaryClass` and `btnGhostClass`: quieter secondary actions.
- `inputClass` and `selectClass`: rounded dark fields with visible lime focus.
- `panelClass` and `outputPanelClass`: bordered dark containers.
- `eyebrowClass`, `sectionLabelClass`, and `fieldLabelClass`: small mono labels.

Use existing loading skeletons, error displays, wallet states, and transaction
phase components for asynchronous actions. Actions that sign or submit a
transaction must show the result and a useful failure message. Keep balances,
fees, basket weights, network, and addresses unambiguous in investor flows.

The home ticker in `HeroSection` is decorative sample content (`aria-hidden`);
it is not a live market feed. Home metrics come from the selected network’s
vault and asset registry APIs. Discover shows vaults after genesis is complete,
so copy about investable vaults should follow that same rule.

## Motion

Motion tokens and transition classes live in `app/globals.css`. Current patterns
include a slow ticker, hero scan line, wallet live dot, modal open and close,
accordion expansion, sliding tab pill, validation shake, shimmer, and staggered
text reveal. Keep motion brief for controls and slower only for ambient effects.
Do not animate financial values in a way that obscures their final state.

The global `prefers-reduced-motion: reduce` rules disable or effectively remove
these animations and transitions. New motion must honor that preference and
must not be required to understand a state change.

## Accessibility and content checks

- Give interactive controls visible keyboard focus and semantic labels. Keep
  navigation, tabs, dialogs, status messages, and errors accessible without
  relying on color alone.
- Mark purely decorative scan lines, grids, ticker sample data, and ornaments
  as hidden from assistive technology.
- Check layouts at narrow mobile widths as well as desktop. Allow long wallet
  addresses and vault names to truncate visually without hiding their identity.
- Use precise action copy: “Deposit”, “Redeem”, “Claim”, and “Create” should
  match the operation the user is about to perform. Show the selected network
  near actions where a wrong choice would matter.
- Keep token, fee, and fiat units explicit. A displayed estimate should not
  read like a guaranteed settlement amount.
