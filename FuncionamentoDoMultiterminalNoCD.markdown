Funcionamento do Multiterminal no LiveCD do Moodle Provas
=========================================================

Na versão atual (novembro de 2014), há duas opções de multiterminal no menu de inicialização, conforme você pode ver na imagem abaixo, a única diferença entre elas é que a segunda opção passa o parâmetro **switch_vgas** para o kernel (apenas para que ele possa ser lido do arquivo */proc/cmdline*), este parâmetro é identificado pelo script de *pré-setup* do pacote *moodle-multiseat* e inverte a inicialização das placas de vídeo. Essa segunda opção foi adicionada pois o X



![boot_menu1](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/bf4ba274c0/boot_menu1.png)

O comportamento esperado é o seguinte:

1. Após selecionar no menu de inicialização a opção que tem [multiterminal 1] o sistema começará a carregar;

2. A tela de configuração do teclado aparecerá no primeiro monitor (o segundo monitor permanecerá desligado), o usuário deve pressionar a tecla F1 do teclado que estiver na frente deste monitor;

3. Depois a tela de configuração do mouse aparecerá no mesmo monitor, o usuário deve pressionar e soltar o botão esquerdo do mouse que estiver na frente deste monitor;

4. Então o desktop do primeiro monitor carregará;

5. Agora o segundo monitor ligará e mostrará a tela de configuração do teclado, o usuário deve pressionar a tecla F1 do teclado que estiver na frente deste monitor;

6. Depois a tela de configuração do mouse aparecerá no mesmo monitor, o usuário deve pressionar e soltar o botão esquerdo do mouse que estiver na frente deste monitor;

7. Agora o desktop do segundo monitor carregará.
