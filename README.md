# Declarative Gradle - Language Server

> [!WARNING]
> This repository is archived. It holds the language server of DCL.
>
> In the new design of Declarative Gradle, DCL, the Declarative Configuration Language, is replaced by XDL, and DCL is removed in Gradle 10.0. XDL is documented on https://declarative.gradle.org/.
>
> For the language server of XDL, see [xdl-lsp](https://declarative.gradle.org/tools/xdl-lsp/).

This project implements an [LSP](https://microsoft.github.io/language-server-protocol/) server for [Declarative Gradle](https://declarative.gradle.org/).

## How to use?

The LSP project can be built and packaged by simply running `./gradlew shadowJar`.

The runnable JAR can then be found at [./lsp/build/libs/lsp-all.jar](./lsp/build/libs/lsp-all.jar).

## Integrations

This server can be used in the integrations below:
 - VSCode: https://github.com/gradle/declarative-vscode-extension
 - Buildship (Eclipse): https://github.com/hegyibalint/buildship

Please refer to the respective projects for more information on how to use the LSP server.
