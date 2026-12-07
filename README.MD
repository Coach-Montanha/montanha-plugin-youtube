# Montanha Plugin YouTube Music

Plugin de YouTube Music para o [Spotube](https://github.com/KRTirtho/spotube), mantido no ecossistema Montanha como parte do **Montanha Music Lab**. Ele permite usar e importar a biblioteca do YouTube Music dentro do Spotube, buscando metadados (faixas, álbuns, curtidas, recomendações) pela API InnerTube do YouTube.

> A implementação InnerTube foi portada do [Metrolist](https://github.com/metrolist/metrolist) — veja o projeto original em https://metrolist.cc

## Como funciona

- Plugin **Kotlin Multiplatform** (alvos `js` + `jvm`), módulo único `:spotube_plugin_youtube_music`.
- O ponto de entrada é `main()` em `src/jsMain/kotlin/.../js.kt`, compilado para JS via **Zipline** e carregado pelo Spotube em runtime.
- O plugin recebe do host as APIs `WebViewAPI`, `PersistedStorageAPI`, `CryptoAPI` e `SystemInformationAPI`, e expõe `MetadataUserAPI` + `MetadataTrackAPI`.
- `plugin.json` declara as capacidades `PERSISTENT_STORAGE`, `NETWORK_REQUESTS`, `WEBVIEW` e a habilidade `METADATA`.
- HTTP via cliente **Ktor**; versões no catálogo `gradle/libs.versions.toml` (Kotlin 2.3.21, Zipline 1.27.0, Ktor 3.4.3).

Funciona melhor com o plugin de fonte de áudio NewPipe do Spotube selecionado como fonte padrão de áudio.

## Pré-requisitos

- JDK compatível com o Gradle do projeto — versão exata **não verificada** neste repositório.
- Chrome/Chromium instalado (os testes JS rodam no Karma com `ChromeHeadless`).
- A dependência `spotube-plugin-interfaces` (`org.spotube.spotube:plugin_interfaces`) precisa estar resolvível no Maven Central ou em `mavenLocal()` — se faltar, publique-a localmente antes.

## Build e testes

```bash
./gradlew :spotube_plugin_youtube_music:jsBrowserTest           # testes JS (Karma + Chrome headless)
./gradlew :spotube_plugin_youtube_music:jsBrowserDistribution  # build do bundle JS
./gradlew :spotube_plugin_youtube_music:jvmTest                # testes JVM
./gradlew :spotube_plugin_youtube_music:check                  # lint + testes de todos os alvos
```

Detalhes de arquitetura, layout de fontes, APIs implementadas e armadilhas conhecidas estão em [AGENTS.md](AGENTS.md).

## Instalação no Spotube / Montanha Music Lab

**Não verificado:** este repositório não documenta como instalar o plugin compilado no Spotube ou no Montanha Music Lab. Não invente o passo a passo — confirme no repositório do Montanha Music Lab antes de documentar aqui.

## Licença

[AGPL-3.0](LICENSE)
