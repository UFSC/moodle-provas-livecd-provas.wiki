Configurando um Servidor de Boot Remoto PXE
===========================================

Instalação de pacotes no servidor (Ubuntu)
------------------------------------------

### Servidor TFTP

```
sudo apt-get install tftpd-hpa xinetd isc-dhcp-server
```

### Servidor NFS

```
sudo apt-get install nfs-kernel-server
```

Configuração
------------

### Diretório /var/lib/tftpboot

Este diretório será a base do sistema de boot remoto, ele conterá os _filesystems_ exportados pelo servidor NFS, as configurações do menu de inicialização e os arquivos binários dos _loaders_ PXE (provenientes do _Syslinux).


### Diretório /var/lib/tftpboot/export

Diretório que contêm os pontos de montagens das ISOs (ou o _filesystem_ raíz de algum sistema). Este diretório é referenciado nos arquivos de configuração.


### /etc/fstab

Por conveniência as ISOs podem ser montadas no _fstab_, por exemplo:

```
/home/moodle/isos/provas-3.2-20150827_i386.iso /var/lib/tftpboot/export/provas3_32 udf,iso9660 user,ro,loop 0 0
```

### /etc/exports

Cada ponto de montagem presente em /var/lib/tftpboot/export deve ser exportado neste arquivo de configuração do servidor NFS, por exemplo:

```
/var/lib/tftpboot/export/provas3_32	150.162.0.0/16(ro,sync,no_wdelay,insecure_locks,insecure,no_root_squash,no_subtree_check)
```

**OBS**: _150.162.0.0/16_ é o endereço da rede que terá acesso ao servidor NFS, configure de acordo com a sua rede.



Menu de Inicialização
---------------------

O menu de inicialização é baseado no Syslinux, assim como o [menu de inicialização do CD](ConfiguracaoMenuDeBoot), portanto a configuração visual dele é igual.


### Suporte a UEFI



Outras Informações
------------------

### Estrutura do Servidor de Boot Remoto da UFSC


![Diagrama_Rede_UFSC](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/cbfc6aa9c0fd68e6db5ea34f1ef502db/Diagrama_Rede_UFSC.jpg)


### ISO para Boot Remoto Polos


![Diagrama_Rede_Polo](https://gitlab.setic.ufsc.br/moodle-provas/livecd-provas/uploads/f08e63cab743500172a2e6d82e3c5d43/Diagrama_Rede_Polo.jpg)
