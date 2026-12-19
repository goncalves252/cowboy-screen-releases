# Cowboy Screen

**Versão documentada 1.4.5** · O aplicativo só instala atualizações após sua confirmação.

Aplicativo para personalizar LCDs compatíveis no Windows 10 e 11 x64.

**[Baixar Cowboy-Screen-Setup.exe](https://github.com/goncalves252/cowboy-screen-releases/releases/latest/download/Cowboy-Screen-Setup.exe)**

Encerre a versão anterior com **Sair** na bandeja e execute o instalador. Autorize o Setup para instalar o sensor de CPU. Depois, abra **Cowboy Screen (instalado)** no menu Iniciar. Temas e preferências ficam na sua conta. A leitura independente de temperatura requer o PawnIO oficial assinado e uma CPU compatível.

## Compatibilidade

- **LCD TXW818, 960 × 480:** conexão automática validada no Jungle Leopard Pro Flow 360.
- **LCD TXW818, 480 × 320, 480 × 480 e 360 × 360:** variantes experimentais identificadas pela resposta do painel.
- **Turing Smart Screen, revisões A, B, C e D:** suporte experimental verificado por simulação. Selecione família e porta em **Saída do LCD**; a revisão C também requer o tamanho do painel.

### Editor RGB na versão 1.4.5

Escolha uma animação na biblioteca de **Efeito** e ajuste as cores, a velocidade e o brilho. Em **Layout**, arraste os dispositivos para posicioná-los na onda. Ao abrir RGB, o app busca as fotos nos sites dos fabricantes para os dois Razer, o QuadCast S e o kit Corsair CMP32GX5M2B6000Z30. O cartão mostra a fonte. A miniatura fica no perfil local. Sem correspondência ou conexão, aparece uma ilustração. **Trocar imagem** dá prioridade à sua foto.

**Verificar todos** consulta as conexões sem enviar cores. **Aplicar a todos** verifica novamente e sincroniza as zonas compatíveis. Para controlar apenas uma zona, abra o cartão, use **Verificar** e clique em **Aplicar**. Confira nos cartões as falhas e os destinos ignorados. Um comando aceito pela API não garante que os LEDs mudaram.

- **Razer BlackWidow Chroma V2 e DeathAdder Elite** exigem o Synapse aberto e o Chroma Apps ativo. O app exige um único dispositivo USB do modelo e bloqueia o envio se houver outro Razer desconhecido. **Aplicar** só indica sucesso após o Chroma aceitar o efeito por categoria.
- **Memória Corsair** exige iCUE aberto, acesso de terceiros autorizado e módulos com LEDs reconhecidos pelo SDK. Instale o SDK oficial iCUE 4 x64. A DLL `iCUESDK.x64_2019.dll` não acompanha o aplicativo.
- **GeForce RTX 4080** só permite controle se a NVAPI informar uma zona compatível em modo manual.
- **JBL Quantum910 Wireless, HyperX QuadCast S, ASRock X870 Riptide WiFi e TXW818** são identificados sem controle RGB. Isso não afeta o uso do LCD.

Nos cartões Razer, **Identificado** indica que o Windows reconheceu o modelo. **Verificado** indica que o USB foi confirmado. Se a consulta do modelo retornar 50, o app testa a saída por categoria ao aplicar. O código 5 indica acesso negado. Confira as permissões e a prioridade em Chroma Apps. **Parar** libera o Chroma ao interromper a animação. Para cor fixa, use **Liberar Chroma**. Se outro programa de iluminação estiver controlando os mesmos dispositivos, pause-o e tente novamente.

## Atualizações

Se o GitHub não responder em 20 segundos durante a busca, a tela libera **Verificar online** para uma nova tentativa. A consulta ocorre em segundo plano.

Em **Configurações → Atualizações**, verifique releases assinadas. Toda instalação de atualização pede confirmação explícita do usuário. O aplicativo preserva os dados durante o reinício. Para atualização offline, use o ZIP e o JSON assinado da mesma release quando compatíveis com o runtime instalado.
