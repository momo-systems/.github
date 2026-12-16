# Momo Systems

<p align="center">
  <img src="https://raw.githubusercontent.com/momo-systems/.github/main/profile/assets/org-banner.png" alt="Momo Systems - stories that text back" width="100%">
</p>

Stories that text back.

## Repositories

| Repository | Tier | Kind | Purpose |
|---|---|---|---|
| `momo-foundation` | Foundation | crate | Shared primitive value types, binding type crates and the scene AST every other Rust crate builds on. |
| `momo-language` | Foundation | crate | Momoscript expression language and the `.momo` authoring language, grammar, diagnostics and Monaco support. |
| `momo-plugin-sdk` | Foundation | sdk | Guest SDK for WASM script plugins: ABI macros, value types and authoring documentation. |
| `momo-plugins` | Foundation | plugins | Official WASM script plugin suite: basictex, live2d, markdown, media, momolog, momoscript, random. |
| `momo-core` | Core | crate | Engine runtime, save model, module contract, WASM plugin host and the calendar module. |
| `momo-cli` | Core | cli | Command-line project validation (`momo-check`) for CI, QA and the skills pipeline. |
| `momo-export` | Core | cli | Project pre-flight, `.momopack` export and LaTeX output (`momo-latex`). |
| `momo-rpy` | Core | crate | Bidirectional Ren'Py (`.rpy`) and Momoscript adapter; optional legacy import path. |
| `momo-sdk` | Frontend base | sdk | Typed frontend contracts: IPC client and transport, module and pane manifests, shape rules and the preview mock host. |
| `momo-ui-kit` | Frontend base | ui | Shared Vue components, design tokens, four-value theme derivation and locale tables. |
| `momo-brand` | Frontend base | assets | Brand assets, palette, fonts, logo and attribution rules. |
| `momo-phone` | Shell | ui | The phone device: frame, geometry, orientation, shell, navigation, home and engine screens. |
| `momo-launcher` | Shell | ui | Launcher, recent projects, project open and the template picker. |
| `momo-frontend` | Shell | ui | Layer-agnostic Vue shell: app bootstrap, router, frame and shell views. |
| `momo-vn-layer` | Layers | layer | Stage and visual-novel presentation, device frame and the `/game` route. |
| `momo-chat-layer` | Layers | layer | Chat module state, rules and phone screens. |
| `momo-social-media` | Layers | layer | Social app module (feed, profiles, comments) and its media rules. |
| `momo-live2d` | Layers | ui | Live2D rendering capability for the VN stage. |
| `momo-editor` | Editor | ui | Studio editor host, pane contract, canvas, layers, inspector and timeline. |
| `momo-audio-editor` | Editor | pane | Optional audio library and editor pane. |
| `momo-story-graph` | Editor | pane | Optional story graph and blueprint pane. |
| `momo-code-editor` | Editor | pane | Optional Monaco code pane with Momo language support. |
| `momo-extensions` | Extensions | sdk | Extension manifest, host, SDK, examples and official registry schema. |
| `momo-extension-registry` | Extensions | registry | Official extension index: manifest schema, validation and curated entries. |
| `momo-engine` | Engine | engine | Linker and assembly: Tauri host, lockfile, sync/codegen CLI, release scripts and docs. |
| `momo-website` | Site | website | Landing page and user-facing site. |
| `momo-docs` | Site | docs | The user manual, built with mdBook. |
| `momo-content` | Content & skills | content | Project templates and example games. |

All repositories: [github.com/momo-systems](https://github.com/momo-systems)

<p align="center">
  <img src="https://raw.githubusercontent.com/momo-systems/.github/main/profile/assets/org-lockup-white-on-charcoal.png" alt="Momo" width="200">
</p>