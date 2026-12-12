# SonoraUI

Extração da biblioteca de componentes de interface do [Sonora](https://github.com/sonorahq/sonora), com apenas os crates dessa biblioteca e os arquivos de que eles dependem. O código veio do commit `3124056ae6d616f377dd9879502028e119d54a7d` desse repositório. Nenhum arquivo dentro dos crates foi alterado: a cópia mantém o conteúdo original, e a diferença fica no `Cargo.toml` da raiz, que declara somente o workspace mínimo para esses crates compilarem.

## O que foi incluído

| Caminho | Conteúdo |
| --- | --- |
| `crates/ui` | A biblioteca de componentes em GPUI: botões, menus, tabelas, diálogos, campos de entrada, animações, shaders WGSL e o tema, entre outros arquivos em `src/`. |
| `crates/icons` | O registro de ícones que a `ui` usa para desenhar os glifos. |
| `crates/i18n` | A internacionalização (Fluent) que fornece os textos da biblioteca. |
| `crates/embed` | O crate auxiliar de build usado por `icons` e `i18n` para embutir os arquivos de `assets/`. |
| `assets/icons` | Os 456 arquivos SVG dos pacotes de ícones, embutidos pelo `build.rs` de `crates/icons`. |
| `assets/i18n` | Os arquivos `.ftl` das 21 localidades, embutidos pelo `build.rs` de `crates/i18n`. |
| `assets/fonts` | Apenas a `Inter-Regular.ttf`, usada pelo exemplo `crates/ui/examples/icons.rs`, com a licença da fonte ao lado. |
| `COPYING` | A licença GPL-3.0-or-later do projeto de origem. |

O restante do Sonora ficou de fora: o aplicativo (`crates/sonora`), as telas (`crates/views`), o motor de áudio e os provedores de streaming não acompanham esta cópia. Os JSONs de temas em `assets/themes` também ficaram de fora, porque quem os carrega é outro crate do aplicativo. As demais fontes de `assets/fonts` servem ao aplicativo e não são referenciadas pela biblioteca.

A disposição em `crates/` e `assets/` na raiz foi mantida de propósito. Os scripts de build de `icons` e de `i18n` procuram os assets em `../../assets/…` a partir do diretório de cada crate, então preservar esse caminho permite reutilizar os `build.rs` sem modificação.

## Como usar

Os crates mantêm os nomes que têm no repositório de origem: `ui`, `icons`, `i18n` e `embed`. Para depender da biblioteca por caminho local, declare o crate `ui` no `Cargo.toml` do seu projeto:

```toml
[dependencies]
ui = { path = "caminho/para/SonoraUI/crates/ui" }
```

Compilar a biblioteca e rodar o exemplo de ícones:

```sh
cargo check -p ui
cargo run --example icons -p ui
```

O código usa a edição 2024 do Rust e o fork `sonorahq/gpui` fixado na revisão `c208660a094818e9c0e9aca8c9611568fc939ad3`, declarado no `Cargo.toml` da raiz.

## Licenças

O código está sob a GPL-3.0-or-later, cujo texto integral está em `COPYING`. Cada pacote de ícones mantém a própria licença, resumida em `assets/icons/LICENSE` e nos arquivos ao lado dos SVGs (Lucide em ISC, Iconoir em MIT, Remix em Apache 2.0, Solar em CC BY 4.0, Simple Icons em CC0, entre outras). A fonte Inter está sob a SIL Open Font License 1.1, em `assets/fonts/LICENSE.txt`.

Quem distribuir trabalhos derivados dessa biblioteca precisa cumprir os termos das licenças aplicáveis a cada parte utilizada.
