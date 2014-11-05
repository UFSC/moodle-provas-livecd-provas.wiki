h1. Restrições de Seguranca do LiveCD

{{>toc}}

h2. Firewall IPv4 e IPv6

As regras básicas do firewall são instaladas pelo pacote _moodle-provas_ no diretório _/etc/iptables_, há um arquivo para cada versão do protocolo IP: *rules.v4* e *rules.v6*.
O carregamento das regras é feito pelo script _iptables-persistent_, instalado em _/etc/init.d/iptables-persistent_.

Os objetivos das regras básicas são os seguintes:

* Bloquear qualquer tipo de acesso a servidores externos.
* Permitir a sincronização de data e horário com qualquer servidor NTP na porta 123.
* Permitir consultas a servidores DNS.
* Permitir acesso a servidores NFS caso o sistema seja iniciado via boot remoto.
* Permitir acesso via SSH caso um usuário administrativo seja ativado na geração do LiveCD (somente para fins de diagnóstico).
* Registrar em arquivos de log todos os pacotes negados na entrada e na saída.

Além das regras básicas instaladas pelo pacote _moodle-provas_, há também as regras de acesso a HTTP e HTTPS, elas são adicionadas na inicialização do sistema pelo script _/opt/provas/start_user_apps.sh_ , baseado nos dados configurados no arquivo global de configuração. Os objetivos principais dessas regras adicionais são:

* Permitir acesso ao servidor do Moodle Provas na porta 80 (HTTP) e 443 (HTTPS).
* Permitir acesso ao servidor de autenticação via CAS na porta 443 (HTTPS).


*OBSERVAÇÕES:*

* O endereço IP do servidor do Moodle Provas é obtido através do nome do host, definido no arquivo de configuração */opt/provas/moodle_provas.conf*.
* O endereço IP do servidor de autenticação CAS é definido diretamente no arquivo de configuração */opt/provas/moodle_provas.conf*.
* A configuração dos arquivos de log do firewall é definida pelo arquivo de configuração */etc/rsyslog.d/21-firewall.conf*, instalado pelo pacote _moodle-provas_.
* O arquivo */opt/provas/moodle_provas.conf* é instalado pelo pacote _moodle-provas-config_.


h2. Teclas de atalho bloqueadas

h3. SysRq

Combinações de teclas que envolvem a tecla SysRq são interpretadas diretamente pelo kernel Linux e permitem ao usuário executar alguns comandos de baixo nível, essa tecla é útil para finalizar o Xorg quando ele congela e para reiniciar o computador sem corromper o sistemas de arquivos, mas no LiveCD nada disso é necessário, portanto ela deve ser desativada. Mais detalhes sobre esta tecla em "Magic SysRq Key":http://en.wikipedia.org/wiki/Magic_SysRq_key.

A tecla SysRq é desativada pelo _sysctl_ através do arquivo _/etc/sysctl.d/10-moodle-provas.conf_, que é instalado pelo pacote _moodle-provas_.

h3. Ctrl+Alt+Fn

Esta combinação de teclas permite alternar do ambiente gráfico para os consoles em modo texto, _Fn_ é uma das teclas de funções, que geralmente vão de F1 até F12.

Ela é desativada pela diretiva _Option DontVTSwitch "true"_ no arquivo de configuração */usr/share/X11/xorg.conf.d/60-moodle-provas.conf* instalado pelo pacote _moodle-provas_.

*OBS:* No modo multiterminal essa opção foi adicionada ao arquivo */opt/provas/multiseat/templates/xorg-seat#.conf.tpl*, que é utilizado para gerar os arquivos de configuração do Xorg de cada _seat_. Neste modo, o arquivo */usr/share/X11/xorg.conf.d/60-moodle-provas.conf* é desativado para evitar conflito nas configurações.

h3. Ctrl+Alt+Backspace

Esta combinação de teclas permite ao usuário encerrar o Xorg, nas versões atuais do Xorg por padrão ela já é desativada, mas por precaução ela é desativada explicitamente nas configurações do LiveCD.

Ela é desativada pela diretiva _Option "DontZap" "true"_ no arquivo de configuração */usr/share/X11/xorg.conf.d/60-moodle-provas.conf* instalado pelo pacote _moodle-provas_.

*OBS:* No modo multiterminal essa opção foi adicionada ao arquivo */opt/provas/multiseat/templates/xorg-seat#.conf.tpl*, que é utilizado para gerar os arquivos de configuração do Xorg de cada _seat_. Neste modo, o arquivo */usr/share/X11/xorg.conf.d/60-moodle-provas.conf* é desativado para evitar conflito nas configurações.

h2. Bloqueio de alguns comandos executáveis

Esta é uma restrição que não é eficaz sozinha, pois ela é baseada na remoção da permissão de execução para os usuários que não são o *proprietário* ou não estão no *grupo proprietário* do executável. Ela não é eficaz sozinha, pois o usuário poderia copiar o programa para seu _HOME_ e utilizando o _chmod_ dar permissão de execução a ele (Os comandos _chmod_ e _chown_ não devem ser desativados, sob pena de quebrar algum script de inicialização da sessão do usuário), por isso deve-se [[RestricoesSeguranca#Remover-a-permissão-de-execução-dos-diretórios-home-e-tmp|Remover a permissão de execução dos diretórios /home e /tmp]] também.

Os comandos bloqueados são adicionados à variável *blocked_commands* utilizando o caminho completo do executável e separados por um espaço em branco, esta variável está disponível no arquivo de configuração *livecd_provas.conf*, ela é utilizada no final da geração do LiveCD para remover a permissão de execução dos comandos listados.

h2. Bloqueio de arquivos contra alteração

Não é viável deixar o _HOME_ do usuário em modo somente leitura, pois alguns processos e os scripts de inicialização da sessão precisam gravar arquivos lá, e também não é eficaz apenas mudar o *proprietário* e o *grupo proprietário de um arquivo*, pois o usuário pode sobrescrever esses dados, já que o proprietário do _HOME_ é ele próprio.

A única forma encontrada de proteger um diretório e seu conteúdo contra alterações no LiveCD foi montando o diretório em modo somente leitura, isso é possível utilizando o parâmetro _--bind_ do comando _mount_ e sem seguida utilizando a opção _remount,ro_, estas ações são executadas pelo script */opt/provas/start_user_apps.sh*, instalado pelo pacote _moodle-provas_.

Este recurso é utilizado apenas para proteger o arquivo de configuração da interface do navegador Firefox, arquivo *userChrome.css*.

h2. Diretório /tmp independente para cada usuário

Esta é uma restrição adicionada especialmente para o modo multiterminal, mas que estará ativa mesmo em modo mono terminal. Ela faz com que um diretório _/tmp_ seja montado para cada usuário que inicia uma sessão, proporcionando o isolamento deste diretório quando há mais de um usuário no sistema, desta forma os usuários do multiterminal não podem trocar arquivos através do _/tmp_.

Esta funcionalidade é ativada da seguinte forma (tudo isso é instalado e executado pelo pacote _moodle-provas_):

1. Adicionar a seguinte linha ao arquivo */etc/pam.d/common-session*, após a linha _session optional  pam_umask.so_.

<pre>
session required  pam_namespace.so
</pre>

2. Criar o arquivo */etc/security/namespace.d/moodle-provas.conf* com o seguinte conteúdo:

<pre>
/tmp        /tmp/tmp-users/         level   root,provas
/var/tmp    /var/tmp/tmp-users/     level   root,provas
/dev/shm    /dev/shm/tmp-users/     level   root,provas
</pre>

*OBS:* Os usuários listados na última coluna, são os usuários para os quais este recurso não será ativado ao iniciar uma sessão.


3. Criar os diretórios listados na segunda coluna do arquivo criado no passo _2_ com a permissão _000_.

<pre>
mkdir -pm 000 /tmp/tmp-users/
mkdir -pm 000 /var/tmp/tmp-users/
mkdir -pm 000 /dev/shm/tmp-users/
</pre>

h2. Remover a permissão de execução dos diretórios /home e /tmp

Remover a permissão de um diretório é possível se ele for montado como uma partição, adicionando o parâmetro _noexec_ para o comando _mount_. Esta restrição é necessária no /home e /tmp, pois como existem comandos que foram bloqueados apenas removendo a permissão de execução, os usuários poderiam copiar o executável e adicionar a permissão de execução com o comando _chmod_, montando as partições com a opção _noexec_ isso não será possível.

Adicionalmente pode-se bloquear binários com bit _suid_ (opção _nosuid_) e bloquear dispositivos especiais (opção _nodev_).

Esta restrição é aplicada pelo pacote _moodle-provas_, através de um patch para o script do _casper_ responsável por gerar o arquivo */etc/fstab* no boot, o patch altera o arquivo */usr/share/initramfs-tools/scripts/casper-bottom/12fstab*, adicionando os parâmetros restritivos ao _/tmp_ e adicionando a linha do _/home_ com os mesmos parâmetros, ficando desta forma:

<pre>
tmpfs /tmp tmpfs nosuid,nodev,noexec 0 0
tmpfs /home tmpfs nosuid,nodev,noexec 0 0
</pre>


*OBS:* A opção _noexec_ inibe a execução de arquivos somente na partição especificada, scripts que são executados com arquivos binários de outras partições que não possuem o parâmetro _noexec_, funcionarão, por exemplo um shell script chamado _meu-script.sh_ gravado no _HOME_ do usuário iniciado desta forma: *$ bash meu-script.sh* , será executado sem problemas.

h2. Documentação

h3. Documentação do Xorg

http://www.x.org/releases/X11R7.6/doc/man/man5/xorg.conf.5.xhtml
http://www.x.org/releases/X11R7.6/doc/man/man1/Xorg.1.xhtml
http://www.x.org/releases/X11R7.6/doc/man/man1/Xserver.1.xhtml

h3. Documentação do /tmp independente

http://tech.ryancox.net/2013/07/per-user-tmp-and-devshm-directories.html
http://www.ibm.com/developerworks/library/l-polyinstantiation/
http://linux.die.net/man/5/namespace.conf