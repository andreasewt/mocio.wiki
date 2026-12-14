### Detecção de bloqueio de tela / reprodução de mídia

Investigar no Windows APIs como GetThreadExecutionState / PowerCreateRequest ou sessões ativas de áudio/vídeo para detectar quando o sistema ou um player/navegador está bloqueando bloqueio de tela ou suspensão (ex.: assistindo vídeo).

Definir critério claro de bloqueio e registrar no mocio.log quando a ação for segurada por esse motivo.

### Comportamento do timer com Don't Sleep e vídeo

Revisar o loop principal para garantir que o timer de ociosidade pause (ou não dispare ações) enquanto o Don't Sleep estiver ativo (by_enable=1 e processo em execução) ou enquanto houver bloqueio por vídeo/reprodução.

Conferir o reset/retomada do contador quando o Don't Sleep for desativado/fechado ou quando o vídeo terminar, evitando disparos atrasados falsos.

### Opção Enable no menu do tray

Adicionar item marcável/alternável Enable no menu do tray (tray_ui.py), habilitado por padrão.

Ao desmarcar Enable, pausar/desabilitar a atuação do programa (monitoramento/ações de energia) sem encerrar o processo, mantendo o menu acessível para reativar.

### Ícone em grayscale embutido no .ico e tooltip

Gerar variação em grayscale do ícone e embutir ambos os estados (colorido e grayscale) dentro do mesmo pacote .ico (mocio.ico) ou alternar dinamicamente ao mudar o estado.

Quando desabilitado via Enable, exibir o ícone em grayscale e atualizar o tooltip do tray para Disabled (voltando ao padrão ao reativar).