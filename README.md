# Cowboy Screen

Aplicativo para personalizar LCDs compatíveis no Windows 10 e 11 x64.

**[Baixar Cowboy-Screen-Setup.exe](https://github.com/goncalves252/cowboy-screen-releases/releases/latest/download/Cowboy-Screen-Setup.exe)**

Encerre a versão anterior com **Sair** na bandeja e execute o instalador. Autorize o Setup para instalar o sensor de CPU. Depois, abra **Cowboy Screen (instalado)** no menu Iniciar. Temas e preferências ficam na sua conta. A leitura independente de temperatura requer o PawnIO oficial assinado e uma CPU compatível.

## Compatibilidade

- **LCD TXW818, 960 × 480:** conexão automática validada no Jungle Leopard Pro Flow 360.
- **LCD TXW818, 480 × 320, 480 × 480 e 360 × 360:** variantes experimentais identificadas pela resposta do painel.
- **Turing Smart Screen, revisões A, B, C e D:** suporte experimental verificado por simulação. Selecione família e porta em **Saída do LCD**; a revisão C também requer o tamanho do painel.

### RGB na versão 1.4.0

- **Editor:** efeitos predefinidos com prévia local antes de aplicar.
- **Corsair/iCUE:** controla somente zonas confirmadas pelo SDK local; requer iCUE e suas dependências, que não são redistribuídas.
- **GeForce/NVAPI:** controla somente zonas RGB confirmadas pela NVAPI; o modelo da GPU sozinho não garante controle.
- **Razer:** os modelos reconhecidos são identificados, mas não há controle nesta versão.
- **JBL, ASRock e TXW818:** somente inventário, sem controle RGB.

O suporte RGB é limitado aos casos descritos acima; não há suporte universal a dispositivos RGB.

## Atualizações

Em **Configurações → Atualizações**, verifique releases assinadas. Toda instalação exige confirmação explícita do usuário. O aplicativo preserva os dados durante o reinício. Para atualização offline, use o ZIP e o JSON assinado da mesma release quando compatíveis com o runtime instalado.
