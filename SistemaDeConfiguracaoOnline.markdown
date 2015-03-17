Sistema de Configuração Online
==============

O sistema de configuração online permite que algumas variáveis do LiveCD de Provas sejam definidas através de um arquivo *JSON*, que deve ser mantido em um servidor web HTTPS (sem autenticação), este arquivo será carregado pelo LiveCD quando a  sessão do usuário iniciar. A estrutura deste arquivo *JSON* também permite a configuração de múltiplas instituições, isto significa que o mesmo LiveCD pode ser utilizado em instituições diferentes, desde que o arquivo *JSON* seja configurado com os dados de cada uma dessas instituições, assim quando o sistema do LiveCD carregar, será exibida uma tela com as instituições cadastradas e o usuário poderá selecionar a instituição desejada, após selecioná-la, o sistema será configurado com os valores definidos para aquela instituição.


Funcionamento
-------------

O sistema é formado pelo arquivo de configuração citado, no formato *JSON* e um programa escrito em Python3, que fica dentro do LiveCD em */opt/provas/online_update.py*.

O programa */opt/provas/online_update.py* é disparado pelo script */opt/provas/start_user_apps.sh* após ele verificar que a conexão com a internet já está funcionando e também verificar se no LiveCD não existe o arquivo */opt/provas/moodle_provas_online.conf*, então este programa fará uma requisição do arquivo JSON ao servidor remoto, definido pela variável *$livecd_online_config_url* no arquivo */opt/provas/moodle_provas.conf*.



OBS: Este recurso foi adicionado na versão 3.1 do LiveCD de Provas em março de 2015.