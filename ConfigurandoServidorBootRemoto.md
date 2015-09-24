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
