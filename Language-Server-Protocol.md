Since 2.11 Xtext supports the language server protocol defined by [vscode](https://github.com/Microsoft/vscode-languageserver-protocol). The actual implementation is based on [this Java binding](https://github.com/TypeFox/ls-api/tree/master/io.typefox.lsapi/src/main/java/io/typefox/lsapi).

The protocol is supported by the editors [listed here](https://github.com/Microsoft/vscode-languageserver-protocol/wiki/Protocol-Implementations#editors-ides-supporting-the-protocol).

A language server can host any number of Xtext languages, that will nicely interact with each other. To start a server, see [ServerLauncher](https://github.com/eclipse/xtext-core/blob/master/org.eclipse.xtext.ide/src/org/eclipse/xtext/ide/server/ServerLauncher.xtend).