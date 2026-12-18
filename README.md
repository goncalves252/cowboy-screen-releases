# Cowboy Screen

**Versão documentada 1.4.1** · O aplicativo só instala atualizações após sua confirmação.

Aplicativo para personalizar LCDs compatíveis no Windows 10 e 11 x64.

**[Baixar Cowboy-Screen-Setup.exe](https://github.com/goncalves252/cowboy-screen-releases/releases/latest/download/Cowboy-Screen-Setup.exe)**

Encerre a versão anterior com **Sair** na bandeja e execute o instalador. Autorize o Setup para instalar o sensor de CPU. Depois, abra **Cowboy Screen (instalado)** no menu Iniciar. Temas e preferências ficam na sua conta. A leitura independente de temperatura requer o PawnIO oficial assinado e uma CPU compatível.

## Compatibilidade

- **LCD TXW818, 960 × 480:** conexão automática validada no Jungle Leopard Pro Flow 360.
- **LCD TXW818, 480 × 320, 480 × 480 e 360 × 360:** variantes experimentais identificadas pela resposta do painel.
- **Turing Smart Screen, revisões A, B, C e D:** suporte experimental verificado por simulação. Selecione família e porta em **Saída do LCD**; a revisão C também requer o tamanho do painel.

### Editor RGB na versão 1.4.1

A nova aba RGB traz uma prévia ampla, controles laterais de efeito, cor, velocidade e brilho e uma grade de cartões com o estado de cada dispositivo. Escolha um dispositivo e clique em **Verificar**. O cartão destaca a seleção ou explica por que o controle está indisponível. A prévia é local. Só **Aplicar** envia o efeito à zona selecionada.

- **Razer BlackWidow Chroma V2 e DeathAdder Elite** exigem o Synapse aberto e o Chroma Apps ativo. O controle pelo Chroma SDK foi validado em simulação. O teste em hardware real ainda está pendente.
- **Memória Corsair** depende do iCUE, de módulos com LEDs reconhecidos pelo SDK e da DLL oficial `iCUESDK.x64_2019.dll`. Essa DLL não foi localizada na máquina de teste e não acompanha o aplicativo.
- **GeForce RTX 4080** só permite controle se a NVAPI informar uma zona compatível em modo manual.
- **JBL Quantum910 Wireless, ASRock X870 Riptide WiFi e TXW818** são identificados sem controle RGB. Isso não afeta o uso do LCD.

Nos cartões Razer, **Identificado** indica que o Windows reconheceu o modelo. **Verificado** indica que o SDK local está disponível. **Controlável** aparece quando o Chroma reconhece uma única unidade do modelo e aceita o comando. **Parar** interrompe a animação e a última cor pode permanecer.

## Atualizações

Em **Configurações → Atualizações**, verifique releases assinadas. Toda instalação de atualização pede confirmação explícita do usuário. O aplicativo preserva os dados durante o reinício. Para atualização offline, use o ZIP e o JSON assinado da mesma release quando compatíveis com o runtime instalado.
