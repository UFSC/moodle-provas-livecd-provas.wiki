h1. Configuração do Xorg em um Multiterminal com 2 placas de vídeo independentes

h2. Especificação do Hardware usado nos testes

* *Processador*: Intel Core2Duo E8500 @3.16GHz
* *Placa mãe*: ECS GF7100/7050PVT-M3 MCP73 - BIOS Release 26/03/2008
* *Placa de vídeo onboard*: NVIDIA Corporation C73 [GeForce 7100 / nForce 630i] (rev a2)
* *Placa de vídeo offboard*: NVIDIA Corporation G72 [GeForce 7300 SE/7200 GS] (rev a1)
* *Memória RAM*: 4GB
* *Disco rígido*: SAMSUNG HD322HJ 1AC0 320GB
* *Monitor 1*: LG Flatron L1755S
* *Monitor 2*: LG Flatron W1952TQ
* *IMPORTANTE*: O parâmetro da BIOS _PCI/PnP Setup -> Init Display First_ foi configurado com o valor _Onboard VGA_, quando ele estava configurado com _PCI-E_, a placa de vídeo offboard desligava o monitor após 10 minutos, mesmo com o gerenciamento de energia do monitor desativado no Xorg (_DPMS_).(*TODO*: testar melhor isso, para levantar mais detalhes).



h2. Versão dos programas utilizados

* *Sistema operacional*: Ubuntu 12.04.1 LTS 32-bit
* *Kernel*: 3.2.0-32-generic-pae i686 ($ uname -a)
* *xserver-xorg*: X.Org X Server 1.11.3 (7.6+12ubuntu1) ($ X -version)
* *LXDE*: 0.5.0-4ubuntu3 ($ dpkg-query -W lxde)
* *Python*: 2.7.3
* *TODO*: Completar a lista

h2. Algumas observações importantes

* Tanto o driver _nouveau_ quanto o driver _nvidia_ funcionaram bem na configuração final, só ocorreram problemas quando usava-se o gerenciador de login _lightdm_ (padrão do ubuntu), nesse caso usando o driver _nouveau_, um dos terminais não carregava o vídeo. OBS: O driver _nvidia_ tem melhor perfomance 3D.

* O driver dos dispositivos de entrada (_input_) no Xorg deve ser o _evdev_, ele é uma interface direta com os dispositivos em _/dev/input/event#_ (Onde # é o número associado ao dispositivo, esse número não é fixo, ele pode mudar a cada boot, principalmente se for conectado algum novo dispositivo de entrada na máquina). O driver _mouse_ faz interface apenas com os _/dev/input/mouse#_ e no nosso caso ele não é útil.

* Nas versões atuais do Xorg não é necessário especificar o driver de vídeo, pois ele identifica o modelo da placa de vídeo e sabe qual driver carregar, caso exista mais de um driver para aquela placa de vídeo, ele tenta carregar cada um deles e para quando carrega um com sucesso, respeitando a ordem de prioridade do driver (TODO: descobrir se essa lista de prioridade é do Xorg mesmo). No caso das placas de vídeo da nvidia, existem 4 drivers possíveis, sendo que o _vesa_ é um driver genérico, são eles em ordem de prioridade: _nvidia_, _nouveau_, _nv_, _vesa_.

* Os monitores LCD testados também funcionaram corretamente sem precisar especificar a resolução, todos carregaram com a resolução nativa (resolução correta do monitor).

h2. Configuração inicial - Pontos chave

* Os terminais (seats) são numerados a partir do número 1 (um).

* Os scripts de inicialização do Xorg devem ser separados para que cada X possa ser iniciado por um usuário diferente, tendo em vista que não é carregado um gerenciador de login, nesse caso é necessário alterar a permissão de inicialização do X, para que usuários comuns consigam iniciá-lo. O procedimento é editar o arquivo: */etc/X11/Xwrapper.config* e deixar a seguinte linha assim: *allowed_users=anybody* . *OBS*: O comando *# dpkg-reconfigure x11-common* também permite alterar esse arquivo via uma interface de terminal.

* Para um multiterminal com 2 seats, devem existir 4 arquivos de configuração do Xorg, 2 são para execução do assistente de configuração (xorg-config1.conf e xorg-config2.conf) e 2 são a configuração final do Xorg que o usuário utilizará (xorg-seat1.conf e xorg-seat2.conf).

* Os arquivos xorg-config#.conf são arquivos que especificam apenas o _BusID_ da placa de vídeo onde o X deve carregar, nenhum dispositivo de entrada está associado, pois nesse momento o servidor X deve aceitar eventos de qualquer teclado ou mouse, pois é o momento da associação destes dispositivos.

* Os arquivos xorg-seat#.conf são arquivos que além de especificar o _BusID_ da placa de vídeo onde o X deve carregar, também contêm a definição do mouse e do teclado associados àquele seat. O caminho dos dispositivos de entrada será padrão, o do mouse será */dev/multiseat/mouse#* e do teclado será */dev/multiseat/keyboard#* (onde # é o número do seat).

* Os dispositivos */dev/multiseat/mouse#* e */dev/multiseat/keyboard#* são criados através de regras do udev (/etc/udev/rules.d/), essas regras devem ser criadas pelo programa de configuração.

h2. Comandos úteis nos testes

*Adicionar usuários*

$ useradd provas1 -m -pprovas1 -cprovas1
$ useradd provas2 -m -pprovas2 -cprovas2

*Remover usuários*

$ userdel provas1
$ userdel provas2

h2. Diversos (*TODO*: Limpar)

* Sobre monitores que desligam após alguns minutos devido ao gerenciamento de energia:
https://help.ubuntu.com/community/MultiseatOneCard
<pre>
# For some reason I was unable to set the following in xorg.conf
# We need to turn off power management of the main X server because it doesn't
# see either of the keyboards and the mice so it will enter power-saving mode
# after 10 minutes
xset s off
xset dpms 0 0 0
xset -dpms
</pre>


Algumas dicas:
---------------------------------------------------
https://bbs.archlinux.org/viewtopic.php?id=142922

Here are some questions which I've solved.

1. Sometimes, some key stroke will generate 'Beep' on seat0.
   A: remember turn on "GrabDevice" on every event input device
2. When I press seat1 keyboard's 'CapsLock', the seat0's 'CapsLock' will enable too.
   A: same as Q1
3. Seat0 will reset after several minutes.
   A: don't set sharevts on seat0 of xdm's Xservers settings.
4. One sound for multiple users.
   A: /etc/pulse/daemon.conf
      daemonize = yes
      system-instance = yes
5. Let flash support pulseaudio
   A: yaourt -S libflashsupport-pulse
-------------------------------------------------

 [Útil]
 lsinput : # apt-get install input-utils


h2. Definindo a sessão padrão - LXDE

*TODO*: Essa configuração substitui a configuração do .xinitrc:

 Definir a sessão padrão do Ubuntu:
 # update-alternatives --config x-session-manager

 É o mesmo que mudar o link simbólico de: /etc/alternatives/x-session-manager para o executável que carrega a sessão do Window Manager, por exemplo:

 /usr/bin/lxsession (LXDE)
 /usr/bin/gnome-session (Padrão do Ubuntu)


*TODO*: Configuração velha com .xinitrc, possivelmente não será usada assim:
*/home/provas1/.xinitrc* e */home/provas2.xinitrc*
<pre>
exec lxsession
</pre>

h2. Arquivos de configurações gerais

"/etc/rc.local":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/rc.local


"/etc/X11/Xwrapper.config":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/X11/Xwrapper.config


"/etc/udev/rules.d/00-multiseat.rules":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/udev/rules.d/00-multiseat.rules (temporário)

h2. Scripts de configuração

"/etc/multiseat/seat1.sh":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/multiseat/seat1.sh

"/etc/multiseat/seat2.sh":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/multiseat/seat2.sh

h2. Arquivos de configuração do Xorg (templates)

"/etc/multiseat/templates/xorg-config#.conf":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/multiseat/templates/xorg-config%23.conf.tpl


"/etc/multiseat/templates/xorg-seat#.conf":https://gitorious.setic.ufsc.br/ubuntu-multiterminal/ubuntu-multiterminal/blobs/master/etc/multiseat/templates/xorg-seat%23.conf.tpl