Sistema de Configuração Online
==============

O sistema de configuração online permite que algumas variáveis do LiveCD de Provas sejam definidas através de um arquivo *JSON*, que deve ser mantido em um servidor web HTTPS (sem autenticação), este arquivo será carregado pelo LiveCD a partir do servidor remoto quando a  sessão do usuário iniciar. A estrutura deste arquivo *JSON* permite a configuração de múltiplas instituições, isto significa que o mesmo LiveCD pode ser utilizado em instituições diferentes, desde que o arquivo *JSON* seja configurado com os dados de cada uma destas instituições, assim quando o sistema do LiveCD carregar, será exibida uma tela com as instituições cadastradas e o usuário poderá selecionar a instituição desejada, após selecioná-la, o sistema será configurado com os valores definidos para aquela instituição.


Funcionamento
-------------

O sistema é formado pelo arquivo de configuração citado, no formato *JSON* e um programa escrito em Python3, que fica dentro do LiveCD em */opt/provas/online_update.py*.

O programa */opt/provas/online_update.py* é disparado pelo script */opt/provas/start_user_apps.sh* após ele verificar que a conexão com a internet já está funcionando e também verificar se no LiveCD não existe o arquivo */opt/provas/moodle_provas_online.conf*, então este programa fará uma requisição do arquivo JSON ao servidor remoto, definido pela variável *$livecd_online_config_url* no arquivo */opt/provas/moodle_provas.conf*.


A Estrutura do Arquivo de Configuração JSON
-------------------------------------------

```
{
  "online_config_version":"1.1",
  "livecd_minimum_version":"3.1",
  "require_load_confirmation":"yes",
  "mainstream_log_server_settings":{
    "log_script_url":"https://wwwexe.inf.ufsc.br/~juliao/provas_receive_logs.php",
    "log_script_token":"f0a320fd52343c42649d48ea545915a9",
    "log_system_files":"/etc/X11/xorg* /var/log/*"
  },
  "institutions":[
    {
      "institution_name":"Universidade Federal de Santa Catarina",
      "institution_moodle_support_email":"suporte@moodle.ufsc.br",
      "moodle_provas_url":"https://provas3.moodle.ufsc.br",
      "moodle_provas_receive_data_path":"/local/exam_authorization/receive_data.php",
      "allowed_tcp_out_ipv4":"150.162.1.108#443 150.162.1.49#443 150.162.1.141#443",
      "allowed_tcp_out_ipv6":"2801:84:0:1009:64e1:3d7:c3ac:f964#80 2801:84:0:1009:64e1:3d7:c3ac:f964#443",
      "ntp_servers":"ntp.ufsc.br a.ntp.br b.ntp.br",
      "show_institution_name_in_desktop":"yes",
      "custom_log_server_settings":{}
    },
    {
      "institution_name":"Instituto Federal de Santa Catarina",
      "institution_moodle_support_email":"suporte@moodle.ifsc.br",
      "moodle_provas_url":"https://provas3.moodle.ifsc.br",
      "moodle_provas_receive_data_path":"/local/exam_authorization/receive_data.php",
      "allowed_tcp_out_ipv4":"150.162.1.108#443 150.162.1.49#443 150.162.1.141#443",
      "allowed_tcp_out_ipv6":"2801:84:0:1009:64e1:3d7:c3ac:f964#80",
      "ntp_servers":"ntp.ifsc.br a.ntp.br",
      "show_institution_name_in_desktop":"yes",
      "custom_log_server_settings":{
        "log_script_url":"https://www.ifsc.edu.br/provas_receive_logs.php",
        "log_script_token":"f0a320fd52383c42649d48ea545915a9",
        "log_system_files":"/etc/X11/xorg* /var/log/*"
      }
    }
  ]
}
```

O Arquivo /opt/provas/moodle_provas_online.conf
-----------------------------------------------

```
#!/bin/bash

allowed_tcp_out_ipv4="150.162.1.108#443 150.162.1.49#443 150.162.1.141#443"
allowed_tcp_out_ipv6="2801:84:0:2::10#443"
institution_moodle_support_email="suporte@moodle.ufsc.br"
institution_name="Universidade Federal de Santa Catarina"
moodle_provas_receive_data_path="/local/exam_authorization/receive_data.php"
moodle_provas_url="https://provas3.moodle.ufsc.br"
ntp_servers="ntp.ufsc.br a.ntp.br b.ntp.br"
show_institution_name_in_desktop="yes"
log_script_token="f0a320fd52383c42649d48ea545915a9"
log_script_url="https://wwwexe.inf.ufsc.br/~juliao/provas_receive_logs.php"
log_system_files="/etc/X11/xorg* /var/log/*"
```



OBS: Este recurso foi adicionado na versão 3.1 do LiveCD de Provas em março de 2015.