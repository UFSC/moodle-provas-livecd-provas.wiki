Funcionamento do Multiterminal no LiveCD do Moodle Provas
=========================================================

Na versão atual (novembro de 2014), há duas opções de multiterminal no menu de inicialização, conforme você pode ver na imagem abaixo, a única diferença entre elas é que a segunda opção passa o parâmetro **switch_vgas** para o kernel (apenas para que ele possa ser lido do arquivo */proc/cmdline* posteriormente), este parâmetro é identificado pelo script de *pré-setup* do pacote *moodle-multiseat* e inverte a inicialização das placas de vídeo.

Esta segunda opção foi adicionada pois o primeiro Xorg que era inicializado, às vezes congelava e ficava com a tela preta quando o segundo Xorg era inicializado no segundo terminal (sem gerar erros no log), dependendo de qual placa de vídeo era inicializada primeiro. Nessa versão em que isso foi verificado, as placas de vídeo eram inicializadas juntas (um Xorg era carregado em cada uma) e uma tela de "Aguarde..." era exibida no segundo terminal, até que o primeiro estivesse com o teclado e mouse alocados. Na versão atual do LiveCD o Xorg do segundo terminal só é inicializado após o primeiro ter sido configurado, dessa forma, a opção "Multiterminal 2" do menu de inicialização pode não ser mais necessária, mas é necessário testar em muitos multiterminais para ter certeza que todos funcionam corretamente com a primeira opção (a placa de vídeo primária que pode definida na BIOS de algumas placas mãe, também influencia neste caso).



![menu_boot1](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/40f1dc5b2dfd5d6f577a4191bfa145b1/menu_boot1.png)


Comportamento do Multiterminal
------------------------------

O comportamento esperado quando a opção *[multiterminal 1]* é selecionada em um computador multiterminal compatível, é o seguinte:

1\. Após selecionar no menu de inicialização a opção que tem **[multiterminal 1]** o sistema começará a carregar;

2\. A tela de configuração do teclado aparecerá no **primeiro monitor** (o segundo monitor permanecerá desligado), o usuário deverá pressionar a **tecla F1** do teclado que estiver na frente deste monitor;

![seat1_keyboard1](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/7f329cd5e90b83e693e226c42ab09f98/seat1_keyboard1.png)

3\. Depois a tela de configuração do mouse aparecerá no mesmo monitor, o usuário deverá pressionar e soltar o **botão esquerdo do mouse** que estiver na frente deste monitor;

![seat1_mouse1](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/cb6f7ced14bdd32bb260f21f3fffe441/seat1_mouse1.png)

4\. Então a área de trabalho do **primeiro monitor** carregará e o navegador será iniciado (se a internet estiver funcionando);

5\. Agora o **segundo monitor** ligará e mostrará a tela de configuração do teclado, o usuário deverá pressionar a **tecla F1** do teclado que estiver na frente deste monitor;

![seat2_keyboard1](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/15c93b824836a19b57bb166cc3934b18/seat2_keyboard1.png)

6\. Depois a tela de configuração do mouse aparecerá no mesmo monitor, o usuário deverá pressionar e soltar o **botão esquerdo do mouse** que estiver na frente deste monitor;

![seat2_mouse1](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/4fa65d01950767998ac49e1914121469/seat2_mouse1.png)

7\. Agora a área de trabalho do **segundo monitor** carregará e o navegador será iniciado (se a internet estiver funcionando);



### Área de trabalho carregada.

![desktop](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/2e509e39c9/desktop.png)


### Navegador carregado

O navegador *Mozilla Firefox* é carregado automaticamente quando a área de trabalho do usuário carrega, caso a internet esteja funcionando.

![navegador_provas](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/5cbbc691ec/navegador_provas.png)


### Problema com a internet

Caso a internet não esteja funcionando, será exibida a mensagem abaixo. Isto também se aplica aos locais onde só está disponível conexão via rede sem fio, neste caso ela deverá ser configurada manualmente clicando com o botão esquerdo no ícone de rede (aquele em forma de *leque*) do lado do relógio do sistema.

![desktop_sem_internet](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/90edb7e0f6/desktop_sem_internet.png)!

