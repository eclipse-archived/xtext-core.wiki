Since 2.11 Xtext supports the [Language Server Protocol](https://github.com/Microsoft/language-server-protocol). The actual implementation is based on the [lsp4j](https://github.com/eclipse/lsp4j) Java binding, see [this blog post](http://typefox.io/the-language-server-protocol-in-java) for more information.

The protocol is supported by the editors [listed here](https://github.com/Microsoft/vscode-languageserver-protocol/wiki/Protocol-Implementations#editors-ides-supporting-the-protocol).

A language server can host any number of Xtext languages, which will nicely interact with each other. To start a server, see [ServerLauncher](https://github.com/eclipse/xtext-core/blob/master/org.eclipse.xtext.ide/src/org/eclipse/xtext/ide/server/ServerLauncher.java).