h1. Sistema de Configuração Automática do Multiterminal


h2. Passos lógicos para configuração do multiterminal

# Identificar o BusId de cada placa de vídeo e gravar os arquivos finais em /etc/X11/xorg-config#.conf e /etc/X11/xorg-seat#.conf a partir dos modelos em /etc/multiseat/templates/
# Identificar quais eventos em /dev/input/event* são mouses e quais são teclados.
# Iniciar uma thread para cada mouse, monitorando o evento BTN_MOUSE. Iniciar uma thread para cada teclado monitorando o evento KEY_F1 para o seat1 e KEY_F2 para o seat2.
# ==== Em uma janela rodando no X do seat# (iniciar com _xinit <configurador> -- parâmetros-Xorg-seat#_), solicitar que o usuário pressione a tecla F# (F1 - seat1, F2 - seat2) para identificar o teclado e aguardar uma mensagem especifica para o seat# pelo dbus para evento de teclado. Fazer o mesmo processo paralelamente para cada seat#. Não necessariamente será utilizado dbus, pois talvez seja possível fazer a comunicação através de algumas variáveis globais com mutex ou algo do tipo, tendo em vista que serão usadas threads.
# ==== Após o evento 3.1 ocorrer, solicitar que o usuário pressione o botão esquerdo do mouse e aguardar a mensagem para o evento de mouse, se outro seat já estiver aguardando esse tipo de mensagem, então espere ele terminar, respeitando-se esta regra, deve-se fazer o mesmo processo paralelamente para cada seat#.
# ==== Quando cada instância do item 3.1 e 3.2 for concluída, criar a regra no udev (teclado e mouse) e mandar o udev lê-las (comando # udevadm trigger, NOTA: verificar se esta é a forma correta de recarregar regras no udev). Não esquecer de finalizar as threads que monitoram os eventos.
# ==== Finalizar o programa de configuração que está rodando no X do seat# e deixar o X do usuário iniciar (quando o processo do configurador finalizar, uma opção é usar wait($PID) no rc.local).

h2. Dependências de software

h3. Python 2.7

Procedimento de instalação:

_apt-get install python2.7_

Versão utilizada: 2.7.3-0ubuntu3.1

h3. Módulo python-evdev - http://packages.python.org/evdev/

Procedimento de instalação:

_apt-get install python-pip python2.7-dev_
_pip install evdev_

Versão utilizada: 0.3.1

h3. Módulo python-gi - Equivalente ao python-glade2, mas dá suporte para Gtk3

Procedimento de instalação:
_apt-get install python-gi_

Versão utilizada: 3.2.2-1~precise

h3. Módulo python-zmq

Procedimento de instalação:

_apt-get install python-zmq_

Versão utilizada: 2.1.11-1


h3. Módulo python-yaml

Procedimento de instalação:

_apt-get install python-yaml_

Versão utilizada: 3.10-2


h3. Editor de interface gráfica com GTK/Glade

OBS: Este pacote é necessário apenas para editar as janelas do assistente de configuração do multiseat, arquivo /etc/multiseat/interface/interface.glade.

Procedimento de instalação:
_apt-get install glade_

Versão utilizada: 3.12.1-0ubuntu1

h2. Imagens originais utilizadas no programa

* Teclado: https://commons.wikimedia.org/wiki/File:Computer_keyboard_US.svg
* Mouse: https://commons.wikimedia.org/wiki/File:Souris_schema_svg.svg

As imagens acima foram editadas com o software _Inkscape_ (versão 0.48.3.1-1ubuntu1.1), disponível no repositório oficial do Ubuntu.