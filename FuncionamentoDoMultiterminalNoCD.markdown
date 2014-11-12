Funcionamento do Multiterminal no LiveCD do Moodle Provas
=========================================================

Na versão atual (novembro de 2014), há duas opções de multiterminal no menu de inicialização, conforme você pode ver na imagem abaixo, a única diferença entre elas é que a segunda opção passa o parâmetro **switch_vgas** para o kernel (apenas para que ele possa ser lido do arquivo */proc/cmdline* posteriormente), este parâmetro é identificado pelo script de *pré-setup* do pacote *moodle-multiseat* e inverte a inicialização das placas de vídeo.

Esta segunda opção foi adicionada pois o primeiro Xorg que era inicializado, às vezes congelava e ficava com a tela preta quando o segundo Xorg era inicializado no segundo terminal (sem gerar erros no log), dependendo de qual placa de vídeo era inicializada primeiro. Nessa versão em que isso foi verificado, as placas de vídeo eram inicializadas juntas (um Xorg era carregado em cada uma) e uma tela de "Aguarde..." era exibida no segundo terminal, até que o primeiro estivesse com o teclado e mouse alocados. Na versão atual do LiveCD o Xorg do segundo terminal só é inicializado após o primeiro ter sido configurado, dessa forma, a opção "Multiterminal 2" do menu de inicialização pode não ser mais necessária, mas é necessário testar em muitos multiterminais para ter certeza que todos funcionam corretamente com a primeira opção (a placa de vídeo primária que pode definida na BIOS de algumas placas mãe, também influencia neste caso).



![boot_menu1](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/bf4ba274c0/boot_menu1.png)


Comportamento do Multiterminal
------------------------------

O comportamento esperado quando a opção *[multiterminal 1]* é selecionada em um computador multiterminal compatível, é o seguinte:

1. Após selecionar no menu de inicialização a opção que tem **[multiterminal 1]** o sistema começará a carregar;

2. A tela de configuração do teclado aparecerá no **primeiro monitor** (o segundo monitor permanecerá desligado), o usuário deverá pressionar a **tecla F1** do teclado que estiver na frente deste monitor;

3. Depois a tela de configuração do mouse aparecerá no mesmo monitor, o usuário deverá pressionar e soltar o **botão esquerdo do mouse** que estiver na frente deste monitor;

4. Então a área de trabalho do **primeiro monitor** carregará e o navegador será iniciado (se a internet estiver funcionando);

5. Agora o **segundo monitor** ligará e mostrará a tela de configuração do teclado, o usuário deverá pressionar a **tecla F1** do teclado que estiver na frente deste monitor;

6. Depois a tela de configuração do mouse aparecerá no mesmo monitor, o usuário deverá pressionar e soltar o **botão esquerdo do mouse** que estiver na frente deste monitor;

7. Agora a área de trabalho do **segundo monitor** carregará e o navegador será iniciado (se a internet estiver funcionando);


### Área de trabalho carregada.

![desktop](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/2e509e39c9/desktop.png)


### Navegador carregado

O navegador *Mozilla Firefox* é carregado automaticamente quando a área de trabalho do usuário carrega, caso a internet esteja funcionando.

![navegador_provas](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/5cbbc691ec/navegador_provas.png)


### Problema com a internet

Caso a internet não esteja funcionando, será exibida a mensagem abaixo. Isto também se aplica aos locais onde só está disponível conexão via rede sem fio, neste caso ela deverá ser configurada manualmente clicando com o botão esquerdo no ícone de rede (aquele em forma de *leque*) do lado do relógio do sistema.

![desktop_sem_internet](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/90edb7e0f6/desktop_sem_internet.png)


Opções adicionais
-----------------

### Ajuda no menu de inicialização

A seguinte tela de ajuda é exibida no menu de inicialização ao pressionar a tecla *F1*.

![boot_menu3](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/a8b176819e/boot_menu3.png)


### Verificando a integridade do CD

No menu de inicialização existe a opção *Verificar defeitos no CD*, ela comparará o *hash MD5* dos arquivos listados no *md5sum.txt*, presente na raíz do CD, com o *hash MD5* calculado naquele momento, após todos os arquivos serem testados, será exibida uma mensagem informando se algum erro foi encontrado, similar a tela abaixo (atualmente as mensagens são exibidas em inglês e quando o LiveCD é gravado em um *pendrive*, os arquivos do *ISOLINUX* não são copiados, então é normal aparecer erros relacionados ao diretório */isolinux* nessa verificação quando ela é realizada em um *pendrive*.

![cd_check_errors](https://gitlab.setic.ufsc.br/uploads/moodle-provas/livecd-provas/c641acbe10/cd_check_errors.png)


