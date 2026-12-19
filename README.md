# Cowboy Screen

**Versão documentada 1.4.8** · O aplicativo só instala atualizações após sua confirmação.

Aplicativo para personalizar LCDs compatíveis no Windows 10 e 11 x64.

**[Baixar Cowboy-Screen-Setup.exe](https://github.com/goncalves252/cowboy-screen-releases/releases/latest/download/Cowboy-Screen-Setup.exe)**

Encerre a versão anterior com **Sair** na bandeja e execute o instalador. Autorize o Setup para instalar o sensor de CPU. Depois, abra **Cowboy Screen (instalado)** no menu Iniciar. Temas e preferências ficam na sua conta. A leitura independente de temperatura requer o PawnIO oficial assinado e uma CPU compatível.

## Compatibilidade

- **LCD TXW818, 960 × 480:** conexão automática validada no Jungle Leopard Pro Flow 360.
- **LCD TXW818, 480 × 320, 480 × 480 e 360 × 360:** variantes experimentais identificadas pela resposta do painel.
- **Turing Smart Screen, revisões A, B, C e D:** suporte experimental verificado por simulação. Selecione família e porta em **Saída do LCD**; a revisão C também requer o tamanho do painel.

### Editor RGB na versão 1.4.8

Escolha uma animação na biblioteca de **Efeito** e ajuste as cores, a velocidade e o brilho. Em **Layout**, arraste os dispositivos para posicioná-los na onda. Ao abrir RGB, o app busca as fotos nos sites dos fabricantes para os dois Razer, QuadCast S, ASRock X870 Riptide WiFi, JBL Quantum910 Wireless e Corsair CMP32GX5M2B6000Z30. No cartão TXW818, confirme **Pro Flow 360?** apenas se esse for seu cooler. O app então busca a foto da Jungle Leopard e grava a identificação neste perfil para o mesmo VID/PID. Use **Desvincular** ao trocar de cooler. A foto aparece nos cartões, no Layout e na prévia individual. Arraste a própria foto no Layout. A faixa colorida simula o efeito e o cartão mostra a fonte. A miniatura fica no perfil local. Sem correspondência ou conexão, aparece uma ilustração. **Trocar imagem** dá prioridade à sua foto.

**Verificar todos** consulta as conexões sem enviar cores. **Aplicar a todos** verifica novamente e sincroniza as zonas compatíveis. Para controlar apenas uma zona, abra o cartão, use **Verificar** e clique em **Aplicar**. Confira nos cartões as falhas e os destinos ignorados. Um comando aceito pela API não garante que os LEDs mudaram.

- **Razer BlackWidow Chroma V2 e DeathAdder Elite** têm controle experimental via HID do Windows, sem Synapse, iCUE ou outro aplicativo RGB. Conecte uma unidade por modelo. O teste local confirmou a resposta ao comando de cor e o retorno ao modo normal. A mudança física dos LEDs não foi verificada visualmente. Use **Parar** nas animações ou **Liberar HID** após cor fixa.
- **Memória Corsair Dominator Titanium** aparece sem controle. Falta um protocolo direto validado. O editor não acessa SMBus.
- **GeForce RTX 4080** só permite controle se a NVAPI informar uma zona compatível em modo manual.
- **JBL Quantum910 Wireless, HyperX QuadCast S, ASRock X870 Riptide WiFi e TXW818** são identificados sem controle RGB. Isso não afeta o uso do LCD.

O aplicativo não instala drivers RGB nem fecha outros programas. Com o dispositivo ocupado ou incompatível, o cartão mostra a falha. Na RTX 4080 o identificador não comprova a edição comercial. Sem foto exata, use **Trocar imagem**.

## Atualizações

Se o GitHub não responder em 20 segundos durante a busca, a tela libera **Verificar online** para uma nova tentativa. A consulta ocorre em segundo plano.

Em **Configurações → Atualizações**, verifique releases assinadas. Toda instalação de atualização pede confirmação explícita do usuário. O aplicativo preserva os dados durante o reinício. Para atualização offline, use o ZIP e o JSON assinado da mesma release quando compatíveis com o runtime instalado.
