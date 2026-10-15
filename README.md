<h1 align="center">DesignCraft</h1>

<p align="center">
  <b>Diagramação e publicação: uma reimplementação clean-room e de código aberto do Adobe InDesign, refeita em Rust puro.</b>
</p>

<p align="center">
  Uma versão rápida, de código aberto e clean-room do fluxo de trabalho do Adobe InDesign. Roda nativamente no macOS,
  Windows e Linux, e no navegador via WebAssembly.<br>
  <i>Da equipe ArtCraft.</i>
</p>

<p align="center">
  <img alt="Escrito em Rust" src="https://img.shields.io/badge/written%20in-Rust-4d7a0a?style=flat-square&logo=rust&logoColor=white">
  <img alt="Roda no macOS, Windows, Linux e na web" src="https://img.shields.io/badge/runs%20on-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20Web-7bb51c?style=flat-square">
  <img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-4d7a0a?style=flat-square">
  <img alt="Controlável por agentes via MCP" src="https://img.shields.io/badge/agents-MCP-7bb51c?style=flat-square">
</p>

> [!NOTE]
> **Cópia privada** de [storytold/designcraft](https://github.com/storytold/designcraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/designcraft"><b>DesignCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/ui-spread.png" alt="DesignCraft mostrando uma página dupla de revista: uma matéria encadeada em três colunas está selecionada com suas portas de entrada/saída e a linha de encadeamento, o painel Controle mostra a posição em paicas e o painel Propriedades, as opções do quadro de texto" width="100%">
  <br><sub><b>Quarterly, edição de primavera</b>: texto corrido encadeado em três colunas, uma citação em destaque com contorno de texto e fólios da página-mãe, tudo composto pelo próprio compositor de parágrafos do DesignCraft.</sub>
</p>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Digital, generativa, música,
> games &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#a-revista-de-exemplo">A revista de exemplo</a> ·
  <a href="#por-que-o-designcraft">Por que o DesignCraft</a> ·
  <a href="#início-rápido">Início rápido</a> ·
  <a href="#web">Web</a> ·
  <a href="#arquitetura">Arquitetura</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#os-crafting-apps">Os Crafting Apps</a> ·
  <a href="#licença-e-créditos">Licença e créditos</a>
</p>

## A revista de exemplo

Cada página abaixo foi diagramada pelo DesignCraft a partir de código (`crates/engine/src/sample.rs`) e exportada
pelo próprio renderizador. Experimente com `Arquivo → Novo → Documento de Exemplo`, ou inicie o app com
`--sample`.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/page-cover.png" alt="Capa de revista The Spring Issue, Nº 01: uma paisagem ao entardecer com colinas roxas em camadas sob um grande sol pálido, com o título serifado branco The Quiet Art of Layout e uma linha fina em itálico abaixo" width="100%"><p align="center"><sub><b>Capa.</b> Um quadro gráfico com sangria total, tipografia de destaque e uma linha fina em itálico.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/page-2.png" alt="Abertura de matéria intitulada Notes on the Grid, com um chapéu laranja FEATURE · DESIGN sobre um fio, uma linha fina em itálico, uma foto larga de paisagem com legenda pequena e duas colunas de texto justificado acima de um fólio QUARTERLY" width="100%"><p align="center"><sub><b>Estilos.</b> Fio do chapéu, título, linha fina, legenda e texto justificado em duas colunas.</sub></p></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/page-3.png" alt="Página de três colunas de texto justificado e hifenizado que contorna uma citação em destaque sombreada dizendo The best layouts disappear. What remains is the story., com um fio em gradiente e o fólio SPRING ISSUE no rodapé" width="100%"><p align="center"><sub><b>Encadeamento, colunas e contorno de texto.</b> Uma matéria corre por três colunas e em volta da citação em destaque.</sub></p></td>
<td width="50%" valign="top"><img src="docs/images/page-4.png" alt="Página Coming Next intitulada Color, Ink and Paper sobre fundo ameixa, com quatro círculos de amostras chamados Ink Plum, Sunset, C=100 M=0 Y=0 K=0 e Paper Warm, acima de um parágrafo curto de texto" width="100%"><p align="center"><sub><b>Amostras.</b> Cores nomeadas e uma amostra de processo CMYK, dispostas como paleta.</sub></p></td>
</tr>
</table>

## Por que o DesignCraft

- **Familiar.** Layout, ferramentas, menus, painéis e atalhos do InDesign: páginas duplas e páginas-mãe,
  quadros e matérias encadeadas, o painel Controle, estilos de parágrafo e de caractere, amostras, contorno
  de texto e mais. Se você conhece o InDesign, já sabe usar.
- **Tipografia bonita.** Um compositor de parágrafos Knuth–Plass (além do de linha única), hifenização por dicionário
  (a lista de palavras Moby, de domínio público, mais nossos próprios padrões treinados), justificação por palavra, letra e
  escala de glifos, controles de manter junto, alinhamento óptico de margem, colunas, grade de linha de base, tabulações, fios e sombreamento.
  As quebras de linha são idênticas na tela e no PDF.
- **Rápido.** Renderização SIMD multithread (vello_cpu), documentos copy-on-write com snapshots de desfazer
  em O(1) e composição em cache.
- **Aberto.** Um formato nativo documentado, importação e exportação IDML, exportação editável para PowerPoint, e exportação PNG, PDF (PDF/X-4, PDF/A-2b)
  e EPUB.

  Sem assinatura, sem servidor de licenças, sem telemetria.
- **Nativo para agentes.** Todo item de menu, gesto de ferramenta, controle de painel e caixa de diálogo pode ser controlado por um
  canal de controle JSON e por um **servidor MCP**, então o Claude e outros agentes podem diagramar e editar
  documentos como um designer. Veja [`docs/control-protocol.md`](docs/control-protocol.md) e
  [`docs/mcp.md`](docs/mcp.md).
- **Em todo lugar.** Um único código Rust para desktop e web.

## Início rápido

O frontend egui exige Rust 1.95 ou mais recente (incluindo os componentes compartilhados `craft-ui`).

```sh
cargo run --release -p designcraft                         # app desktop (tela inicial)
cargo run --release -p designcraft -- --sample             # abre a revista de exemplo
cargo run --release -p designcraft -- --sample --control 7979   # + canal de controle JSON
cargo run --release -p designcraft-cli -- run --sample --all-pages out/       # sem interface: renderiza todas as páginas em PNG
cargo run --release -p designcraft-cli -- commands         # lista todos os comandos
cargo run --release -p designcraft-cli -- script --help    # sintaxe de scripts de comandos (docs/agents.md)
cargo xtask ci                                             # fmt, clippy, testes, recursos, camadas, wasm
```

O texto em japonês (interface e documentos) usa fontes do
[storytold/craft-fonts](https://github.com/storytold/craft-fonts), uma entrada opcional de build (arquivos de
fontes nunca são enviados para cá; veja em craftrules
[`standards/fonts.md`](https://github.com/storytold/craftrules/blob/main/standards/fonts.md)):

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p designcraft   # caminho absoluto
```

Sem ele, o japonês usa as fontes do sistema (nenhuma na web). As builds de release sempre
incluem.

Para controlar um app em execução, envie linhas JSON para `127.0.0.1:7979`. O protocolo está descrito em
[`docs/control-protocol.md`](docs/control-protocol.md).

### Logs

O app desktop grava seus registros de `log` na saída de erro padrão e em `logs/designcraft.log` no
diretório de configurações, ao lado de `ui.json` e `prefs.json` (Linux `~/.config/designcraft/logs/`, ou
`$XDG_CONFIG_HOME/designcraft/logs/`; macOS `~/Library/Application Support/DesignCraft/logs/`;
Windows `%APPDATA%\DesignCraft\logs\`). Uma inicialização por um menu do desktop ou pela Dock não tem
terminal, então este é o arquivo a anexar em um relato de bug: o relatório de panic da proteção contra travamentos e uma
falha ao salvar a recuperação vão parar lá. Cada inicialização move o log anterior para `designcraft.1.log`
(e esse para `designcraft.2.log`), então o log de uma execução que travou sobrevive à próxima inicialização.
O arquivo para de crescer em 16 MiB. `--version` não grava arquivo.

| Variável | Efeito |
|---|---|
| `RUST_LOG` | Níveis de log para a saída de erro padrão e o arquivo de log. Padrão: `info` para os crates do próprio DesignCraft, `warn` para o resto. Diretivas no estilo env_logger substituem isso, por exemplo `RUST_LOG=debug`, `RUST_LOG=warn,designcraft_render=trace` ou `RUST_LOG=info,wgpu_core=warn`; uma diretiva terminada em `*` cobre todo alvo que comece com ela (`designcraft*=debug`). |
| `WGPU_BACKEND` | O backend gráfico que compõe a janela: `dx12`, `vulkan`, `gl` ou `metal` (uma lista separada por vírgulas deixa o wgpu escolher entre eles). Padrão: DirectX 12 no Windows, Vulkan no Linux, Metal no macOS, com OpenGL como alternativa. Definir essa variável também desliga a alternativa de inicialização descrita abaixo. |
| `WGPU_VALIDATION_INDIRECT_CALL` | `1` religa a verificação do wgpu sobre argumentos de desenho indireto. O DesignCraft não desenha nada de forma indireta e a desliga, já que o compute shader de que a verificação precisa não compila em alguns drivers (Metal em uma Intel Iris Pro), o que derrubava o dispositivo antes de a janela abrir. |

O logger está em `apps/designcraft/src/logging.rs`; a build web registra no console do navegador.

### Backend gráfico

A área de trabalho é renderizada na CPU; a GPU só compõe a interface, pelo wgpu. Um
driver de vídeo com falha derruba o processo antes que qualquer código Rust consiga capturá-la, então o
backend é escolhido antes de a janela existir, e uma inicialização que nunca mostrou um quadro é lembrada:
`gpu.json` no diretório de configurações registra o backend em teste até o primeiro quadro ser
apresentado. Um registro que ficou para trás significa que aquele backend travou (ou o app foi encerrado) na
inicialização, então a próxima inicialização tenta o próximo (DirectX 12, Vulkan e depois OpenGL no Windows;
Vulkan e depois OpenGL no Linux) e avisa na barra de status. A lista recomeça quando todos os
backends falharam, ou com uma nova versão do DesignCraft; apague o arquivo ou defina `WGPU_BACKEND` para
começar do zero. Caso real: em um notebook AMD com gráficos híbridos (uma Radeon RX 6800M ao lado de uma
Radeon integrada), o driver Vulkan da AMD falhou na primeira apresentação, e é por isso que o DirectX 12 é
o padrão no Windows. O código está em `apps/designcraft/src/gpu.rs`.

### Web

```sh
cd apps/designcraft-web && trunk build --release          # → dist/web (sirva com qualquer servidor estático)
cd apps/designcraft-web && trunk serve --release          # http://127.0.0.1:8767
```

Você precisa do [trunk](https://trunkrs.dev) e do target `wasm32-unknown-unknown`. O mesmo app roda
pelo web runner do eframe em WebGPU, com WebGL2 como alternativa (`?webgl` força o WebGL2; `?sample` abre
a revista de exemplo). Abrir e Inserir usam o seletor de arquivos do navegador, e soltar arquivos também funciona.
Salvar e Exportar baixam o arquivo. A build web não tem canal de controle.

## Arquitetura

O DesignCraft é um workspace Cargo com o motor em primeiro lugar e separação em camadas garantida (`cargo xtask layers`). O
frontend egui é um crate separado, então a interface pode ser trocada sem mexer no motor.

| Camada | Crates |
|---|---|
| L0 | `geom` (demarcadores, unidades e leitura de medidas, opções de canto) · `color` (CMYK/RGB/Lab, amostras, tintas, gradientes) |
| L1 | `doc` (páginas duplas, páginas, páginas-mãe, camadas, quadros, matérias, estilos) · `fonts` (banco de fontes, shaping, contornos) |
| L2 | `compose` (o motor de texto) |
| L3 | `render` (vello_cpu) |
| L4 | `tools` (eventos de ponteiro → comandos + sobreposições) |
| L5 | `engine` (sessão, histórico, registro de comandos) |
| L6 | `ui-egui` (interface no estilo InDesign, canal de controle) |
| L7 | `apps/designcraft`, `apps/designcraft-cli`, `apps/designcraft-web` |

- **Status e marcos:** [ROADMAP.md](ROADMAP.md) (fase: pré-alpha); quão perto do InDesign: [`docs/target-app-parity.md`](docs/target-app-parity.md); lacunas conhecidas: [`docs/gaps.md`](docs/gaps.md)
- **Regras para colaboradores e agentes** (clean-room, política de recursos, critérios de qualidade): [`AGENTS.md`](AGENTS.md)
- **Recursos incluídos:** todos estão listados com suas licenças em [`ASSETS.md`](ASSETS.md)
- **Ícone e cor do app:** um gato malhado com cachecol de bolinhas sobre o verde do DesignCraft `#7bb51c`; veja [`assets/app-icon/`](assets/app-icon/README.md)

## Downloads

**Novo no DesignCraft?** Baixe pela [página do DesignCraft no getartcraft.com](https://getartcraft.com/apps/designcraft). É o jeito mais fácil de instalar.

**Quer uma build ou formato específico?** No GitHub, a [release mais recente](https://github.com/storytold/designcraft/releases/latest) tem todas as builds listadas abaixo, e [todas as releases](https://github.com/storytold/designcraft/releases) tem as versões anteriores e suas notas. `<ver>` nos nomes dos arquivos é o número da versão, e `SHA256SUMS.txt` lista um checksum para cada arquivo.

### Windows

| Build | Instalador | Portátil |
|---|---|---|
| x64 (Intel/AMD 64 bits) | `designcraft-<ver>-windows-x64.msi` | `designcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon e outros PCs ARM) | `designcraft-<ver>-windows-arm64.msi` | `designcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bits) | `designcraft-<ver>-windows-x86.msi` | `designcraft-<ver>-windows-x86-portable.zip` |

Instaladores e executáveis têm assinatura de código.

### macOS

| Build | Arquivo | Observações |
|---|---|---|
| App, universal (Apple silicon + Intel) | `designcraft-<ver>-macos-universal.dmg` | Assinado e notarizado |
| Ferramenta de linha de comando, universal | `designcraft-cli-<ver>-macos-universal.zip` | Assinada e notarizada |

### Linux

| Formato | x86_64 | aarch64 (ARM64) | Observações |
|---|---|---|---|
| AppImage | `designcraft-<ver>-linux-x86_64.AppImage` | `designcraft-<ver>-linux-aarch64.AppImage` | Roda em qualquer lugar; atualiza-se com o [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (arquivos `.zsync`) |
| Flatpak | `designcraft-<ver>-linux-x86_64.flatpak` | `designcraft-<ver>-linux-aarch64.flatpak` | Em sandbox; `flatpak install --user <arquivo>` |
| Debian/Ubuntu | `designcraft-<ver>-linux-x86_64.deb` | `designcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `designcraft-<ver>-linux-x86_64.rpm` | `designcraft-<ver>-linux-aarch64.rpm` | |
| Arch Linux/Manjaro | `designcraft-<ver>-linux-x86_64.pkg.tar.zst` | `designcraft-<ver>-linux-aarch64.pkg.tar.zst` | `sudo pacman -U <arquivo>`; instala como `ai.storyteller.designcraft`, substituindo um pacote do AUR |
| Tarball | `designcraft-<ver>-linux-x86_64.tar.gz` | `designcraft-<ver>-linux-aarch64.tar.gz` | Descompacte onde quiser |

RISC-V (riscv64): só `designcraft-<ver>-linux-riscv64.tar.gz`, com compilação cruzada; precisa de glibc 2.39+ (Ubuntu 24.04 ou mais recente).

### FreeBSD

| Build | Arquivo |
|---|---|
| x86_64 | `designcraft-<ver>-freebsd-x86_64.tar.gz` |

### Web (WebAssembly)

| Build | Arquivo | Observações |
|---|---|---|
| Site estático | `designcraft-web-<ver>.zip` | Roda em um navegador moderno; hospede em qualquer servidor estático |

## Os Crafting Apps

O DesignCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Edição de imagens: camadas, máscaras, texto e arquivos PSD de verdade | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Ilustração vetorial | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Edição de vídeo, cor e som | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Leitura, organização e proteção de PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics e efeitos visuais | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | **Diagramação e publicação · você está aqui** | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde artistas de todo tipo se encontram: gente que pinta, fotografa, desenha, edita filmes,
  faz tipografia, e gente que ainda está descobrindo o que gosta de criar. Mostre o que você está fazendo,
  peça ajuda, conte o que está quebrado ou o que você gostaria que essas ferramentas fizessem.
  Qualquer que seja seu meio e há quanto tempo você está nisso, você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/designcraft">DesignCraft</a>
</p>

## Licença e créditos

O DesignCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do DesignCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Fontes, ícones, imagens e outros recursos incluídos mantêm suas próprias licenças abertas; cada um está listado
com autor, fonte e licença em [ASSETS.md](ASSETS.md).

As fontes incluídas, e as fontes do craft-fonts incorporadas nas builds de release, estão sob a SIL Open
Font License; todos os ícones da interface são desenhados em código e são originais.

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do DesignCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects e InDesign são marcas comerciais ou registradas da Adobe Inc. nos Estados Unidos e/ou em outros países. O DesignCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Adobe Inc.; esses nomes são usados só para descrever os fluxos de trabalho com que ele é compatível.</sub>

<br>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>
