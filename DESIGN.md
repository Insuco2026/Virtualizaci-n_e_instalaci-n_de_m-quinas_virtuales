---
name: Vocational OS Laboratory
colors:
  surface: '#f8f9ff'
  surface-dim: '#ccdbf3'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d5e3fc'
  on-surface: '#0d1c2e'
  on-surface-variant: '#45464d'
  inverse-surface: '#233144'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006398'
  on-secondary: '#ffffff'
  secondary-container: '#5bb8fe'
  on-secondary-container: '#00476e'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#001f26'
  on-tertiary-container: '#0090a9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#cce5ff'
  secondary-fixed-dim: '#93ccff'
  on-secondary-fixed: '#001d31'
  on-secondary-fixed-variant: '#004b73'
  tertiary-fixed: '#acedff'
  tertiary-fixed-dim: '#4cd7f6'
  on-tertiary-fixed: '#001f26'
  on-tertiary-fixed-variant: '#004e5c'
  background: '#f8f9ff'
  on-background: '#0d1c2e'
  surface-variant: '#d5e3fc'
typography:
  display-hero:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.03em
  display-hero-mobile:
    fontFamily: Space Grotesk
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: -0.01em
  label-spec:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.04em
  ui-action:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.25rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-tablet: 1.5rem
  margin-desktop: 2.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system targets secondary vocational IT students (specifically 3.° Medio Programación focusing on Operating Systems and Virtualization) and vocational technical instructors. The brand aesthetic merges collegiate computer science rigor with the sharp, high-focus clarity of modern developer tools. It avoids juvenile gamification, treating students as nascent systems engineers and cloud technicians.

The visual style is **Modern Technical Precision**:
- Crisp, clinical light workspaces set against authoritative deep slate and navy framing.
- Structural modularity inspired by server racks, hypervisor consoles, and command centers.
- Utilitarian visual hierarchy where commands, architecture specs, status metrics, and step-by-step laboratory procedures take immediate precedence over decorative motifs.
- Visual elements project confidence, structure, and low cognitive load under complex procedural tasks (e.g., hypervisor partitioning, kernel boot sequencing, and virtual networking topologies).

## Colors

The palette enforces structural hierarchy and immediate context switching between narrative instruction, technical syntax, and hardware states:

- **Primary Canvas & Structural Framing (`#0f172a`, `#1e293b`)**: Deep navy-slate used for top-level app bars, terminal blocks, hypervisor frame chrome, and high-emphasis focal headings. Provides authoritative weight.
- **Interactive Action Blue (`#0284c7`, `#2563eb`)**: High-contrast primary triggers, active navigation items, active laboratory steps, and primary interactive diagrams.
- **Tech Accent & Focus Cyan (`#06b6d4`)**: Informational highlights, terminal cursor accents, active connection paths in network topologies, and keyboard shortcut boundaries.
- **Neutral Foundation (`#f8fafc`, `#f1f5f9`, `#e2e8f0`, `#475569`)**: Cool, glare-free background surfaces paired with slate mid-tones for technical borders, diagram grids, secondary copy, and inactive tabs.
- **Semantic Functional States**:
  - Success / Running State: `#059669` (Emerald) for successful builds, running services, matched configurations, and green test passes.
  - Warning / Hardware Alert: `#d97706` (Amber) for uncommitted changes, BIOS deprecation warnings, and memory overhead cautions.
  - Critical / Halt State: `#dc2626` (Red) for kernel panics, IP address collisions, and step failure conditions.

## Typography

The typographic balance relies on three purposeful voices:

1. **Display & Section Headers (`Space Grotesk`)**: Imparts an engineering and computing character with precise geometric proportions, grounding module headers, lab titles, and structural diagram landmarks.
2. **Pedagogical Content & Procedures (`Hanken Grotesk`)**: Ensures exceptional legibility across instructional text, step sequences, and documentation panels. Its tall x-height and clear apertures reduce eye fatigue during extended screen work.
3. **Hardware, Filesystem & Spec Data (`JetBrains Mono`)**: Strict monospace hierarchy reserved for low-level technical identifiers (`VT-x`, `AMD-V`, `.iso`, `.vdi`, `eth0`), memory addresses, environment variables, commands, and parameter tables.

All uppercase metadata labels must use `label-spec` with deliberate positive tracking (+0.04em) for immediate visual identification.

## Layout & Spacing

The laboratory layout follows an asymmetric multi-panel workspace model designed for technical multi-tasking:

- **Split Console Paradigm**: A primary instructional rail (4 or 5 columns on a 12-column desktop grid) paired with an active execution canvas / architecture diagram view (7 or 8 columns).
- **Desktop (1024px and up)**: 12-column fluid grid, 24px gutters, max-width 1600px. Instruction panels stay pinned or independently scrollable while interactive diagrams and terminal previews occupy adjacent viewport space.
- **Tablet (768px – 1023px)**: 8-column layout. Architecture diagrams collapse into full-width expandable drawers; steps flow vertically with a sticky status toolbar.
- **Mobile (Below 768px)**: 4-column layout, 16px margins. Dedicated tab switching between "Procedural Steps", "Topology Visualizer", and "Validation Console".
- **Rhythm**: Component interiors standardize on `space-md` (16px) for compact efficiency without cramping dense parameters.

## Elevation & Depth

This system avoids floating, heavily blurred decorative shadows in favor of **structural containment and crisp micro-depth**:

1. **Layer 0 (Canvas Base)**: `#f8fafc` — Primary flat background.
2. **Layer 1 (Modular Work Panels & Cards)**: `#ffffff` with a crisp 1px border in `#e2e8f0`. Zero blur, direct boundary definition.
3. **Layer 2 (Interactive Flyouts & Diagram Tooltips)**: `#ffffff` surface with a 1px border `#cbd5e1` and a hyper-subtle ambient drop shadow: `0 4px 12px -2px rgba(15, 23, 42, 0.08)`.
4. **Layer 3 (Terminal, Console Windows, and Top Nav)**: Deep surface `#0f172a` or `#1e293b` with a fine outline in `#334155`. These surfaces feel physically mounted into the interface.
5. **Interactive Focus**: Hover and active states do not rely on elevation jumps; they use instant 1px colored focus rings (`#0284c7`) and surface tint transitions (`#f1f5f9`).

## Shapes

The design system adopts a **Soft (Level 1)** geometric standard. 

- Base UI containers, buttons, inputs, and interactive cards strictly feature `4px` (`0.25rem`) rounded corners to reinforce an engineered, panel-mounted instrumentation aesthetic.
- Terminal windows, spec modals, and composite architecture nodes use `8px` (`rounded-lg`).
- Pills and circles are strictly forbidden for layout elements and structural buttons, reserved solely for binary status indicators (e.g., green ping dots, active hypervisor LEDs).
- Monospace spec tags and badges maintain crisp `4px` boundaries with zero pill rounding to maintain tabular alignment.

## Components

### 1. Buttons & Triggers
- **Primary Action (Run, Compile, Deploy)**: Background `#0f172a`, text `#f8fafc`, 4px radius, font `ui-action`. Hover: `#1e293b`. Focus: 2px ring in `#0284c7` with 2px offset.
- **Secondary Action (Inspect, Verify)**: Background `#ffffff`, border 1px solid `#cbd5e1`, text `#0f172a`. Hover: `#f1f5f9`.
- **Accent Action (Execute Shell, Connect Virtual NIC)**: Background `#0284c7`, text `#ffffff`. Hover: `#0369a1`.

### 2. Monospace Technical Spec Chips (Badges)
- High-density tags reserved for terms like `VT-x`, `AMD-V`, `.iso`, `.vdi`, `NAT`, `Bridged`, `UEFI`.
- Structure: 4px border radius, font `label-spec`, uppercase, padding `2px 6px`.
- Styles:
  - *Standard Spec*: Background `#f1f5f9`, text `#334155`, border 1px solid `#e2e8f0`.
  - *Network / Architecture*: Background `#e0f2fe`, text `#0369a1`, border 1px solid `#bae6fd`.
  - *Success / Verified*: Background `#ecfdf5`, text `#047857`, border 1px solid `#a7f3d0`.
  - *Warning / Deprecated*: Background `#fffbeb`, text `#b45309`, border 1px solid `#fde68a`.

### 3. Step-by-Step Laboratory Stepper
- Continuous vertical progress rail with numeric nodes.
- **Active Step**: 1px solid `#0284c7`, left border accent 3px solid `#0284c7`, background `#ffffff`.
- **Completed Step**: Minimal state with `#059669` checkmark badge and subdued instructional text (`#64748b`).
- **Locked / Future Step**: Border 1px dashed `#cbd5e1`, background `#f8fafc`, opacity 0.75.

### 4. Technical Architecture Diagram Canvas
- Background: `#f8fafc` layered with an engineered dot matrix pattern (`#cbd5e1` dots spaced at 16px intervals).
- Hardware / Software Nodes: Rectangular cards with `#ffffff` fill, 1px solid `#94a3b8`, 4px radius, header strip in `#1e293b` with white text.
- Connection Lines: Solid 2px `#64748b` for standard buses, dashed `#0284c7` for virtualized/network paths, labeled with inline monospace micro-chips.

### 5. Input Fields & Parameter Controls
- Height: 36px compact form factor.
- Border: 1px solid `#cbd5e1`, background `#ffffff`, radius 4px.
- Text: `label-code` font for IP addresses, CIDR blocks, file paths, and memory allocation figures (e.g., `4096 MB`).
- Focus: Border color `#0284c7`, 1px drop shadow ring in `#38bdf8`.

### 6. Terminal & Hypervisor Console Frame
- Top bar: `#0f172a` with three minimal indicator pips (`#475569`) and title displayed in `label-code` (`#94a3b8`).
- Console Body: Background `#090d16`, text `#38bdf8` (prompt) and `#e2e8f0` (output).