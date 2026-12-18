# Cowboy Screen

**Aplicativo para Windows que personaliza LCDs de water coolers compatíveis.** Crie temas, use imagens e GIFs, e organize relógio e informações de CPU, GPU e memória pelo editor visual.

**[Baixar o instalador do Cowboy Screen](https://github.com/goncalves252/cowboy-screen-releases/releases/latest/download/Cowboy-Screen-Setup.exe)**

O Setup 1.2.0 pede autorização administrativa uma vez para instalar o serviço de temperatura da CPU. Depois, o app lê a temperatura sem elevação. Temas e preferências existentes são preservados. Para atualizar depois, use **Configurações → Atualizações**.

## Personalização

- Temas, cores, imagens e GIFs.
- Informações do computador, relógio e textos livres.
- Posição e tamanho dos itens pelo editor com mouse.
- Funcionamento em segundo plano e início com o Windows.

## Compatibilidade LCD

A lista distingue o que foi validado fisicamente do que tem apenas implementação experimental. Os perfis experimentais ainda não foram testados em cada painel físico.

| Perfil ou modelo | Estado |
| --- | --- |
| Jungle Leopard Pro Flow 360, TXW818, 960 × 480 | Validado |
| Lovi.Cool TXM818, 480 × 320 | Experimental |
| LovingCool TXW818-ST7701S, 480 × 480 | Experimental |
| Hongtai TXW818-ST7716, 360 × 360 | Experimental |
| Turing/UsbMonitor A, XuanFang B/Flagship, Turing C e Kipye D | Experimental; escolha manual do perfil e da porta na primeira conexão |

A compatibilidade depende do controlador e do protocolo USB; modelos da mesma marca podem usar sistemas diferentes. A e B podem compartilhar identificadores USB, por isso não são detectados automaticamente. A reconexão automática dos perfis A/B/C exige identidade serial única e handshake válido. O perfil D permanece manual.

## Código e downloads

Este repositório público contém o instalador, os pacotes de atualização e esta documentação. O código-fonte próprio fica em repositório privado; os arquivos “Source code” que o GitHub gera automaticamente a partir deste repositório contêm apenas esta documentação. O instalador inclui os avisos e as licenças dos componentes de terceiros.