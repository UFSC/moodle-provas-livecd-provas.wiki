h1. Configurando um Repositório Debian

{{>toc}}

Um repositório Debian é um repositório de pacotes do tipo DEB, utilizado para instalação de pacotes por distribuições baseadas no Debian, como o Ubuntu. Esta página descreverá a configuração de um repositório com pacotes DEB digitalmente assinados.

Para criar o repositório é necessário ter um servidor web instalado e configurado, usualmente o Apache, não é preciso fazer qualquer configuração especial além de criar um virtual host onde o repositório ficará acessível.

*OBS*: O _Codename_ da versão do Ubuntu que aparece ao longo desta página (_precise_), é o Codename referente a versão _12.04_ do Ubuntu, ele pode ser obtido executando o comando: $ @lsb_release -a@

h2. Criando uma chave GPG para tornar o repositório confiável

Para que o comando _apt-get_ confie no repositório que estamos criando, devemos disponibilizar uma chave pública que possa comprovar a confiabilidade dele, para isso iremos gerar uma chave GPG em formato texto, que deverá ser adicionada com o comando apt-key.

h3. Gerando a chave GPG

As chaves geradas são gravadas no diretório _$HOME/.gnupg/_, ou seja, elas são acessíveis apenas pelo usuário que as gerou, lembre disso quando for assinar algum pacote.

Para listar as chaves já cadastradas no GPG, utilize o comando: @$ gpg -k@

Passo a passo para gerar a chave GPG:

# Execute o comando: @$ gpg --gen-key@
# Selecione a opção 4 para gerar uma chave RSA (sign only).
# Selecione o tamanho da chave (pode ser o valor padrão).
# Deixe o tempo de expiração em zero, para a chave não expirar.
# Insira seu nome e email.
# Insira uma frase senha, se desejado (pode deixar em branco).

Se a chave GPG foi criada com sucesso, agora podemos gerar uma chave pública no formato texto, que será usada para informar ao _apt-get_ que nosso repositório é confiável.

h3. Criando um arquivo de chave pública no formato texto

Execute o comando abaixo substituindo o email pelo email usado para gerar a chave GPG.

<pre>
gpg --armor --output admin@moodle.ufsc.br.gpg.key --export admin@moodle.ufsc.br
</pre>

Salve este arquivo na raiz do repositório que ficará acessível pela internet.

h2. reprepro

Além do servidor web, é necessário instalar um gerenciador do repositório, usaremos o "reprepro":http://mirrorer.alioth.debian.org . O _reprepro_ é um aplicativo que atualiza o índice de pacotes disponíveis quando novos pacotes são adicionados. Ele utiliza a Berkeley libdb para armazenar os dados, isso significa que ele não precisa de um servidor de banco de dados como outros aplicativos do mesmo tipo. Sua instalação e configuração será descrita abaixo.

h3. Instalando os pacotes necessários

<pre>
apt-get install dpkg-sig reprepro
</pre>

Crie o diretório onde o repositório ficará, ele também será um virtualhost no Apache.

Na nossa instalação, o reprepro precisa do seguinte arquivo de configuração:

* conf/distributions : descreve o layout do repositório, as distribuições suportadas e os componentes

Este arquivo deve ser criado dentro do diretório *conf*, que por sua vez deve estar dentro do diretório raiz do repositório (virtualhost do Apache).

*conf/distributions*

O campo *Origin* deve ser configurado de acordo com o domínio onde o repositório ficará.

O campo *SignWith* deve ser preenchido com a id da chave GPG, que pode ser obtido listando as chaves GPG cadastradas (comando @$ gpg -k@, campo _uid_), geralmente é o nome e o e-mail, neste formato: *Nome <email@example.org>*.

O conteúdo abaixo pode ser duplicado para adicionar novas distribuições nesse mesmo arquivo, apenas ajustando os campos chaves (_Codename_, _Version_, etc.).

<pre>
Origin: <DOMINIO>
Label: apt repository
Suite: stable
Codename: precise
Version: 12.04
Architectures: i386
Components: main
Description: Repositório de pacotes Debian do Moodle Provas para Ubuntu
SignWith: <GPG_KEY_ID>
</pre>

Utilize o comando de adicionar pacote manualmente, descrito na seção _Comandos úteis_, ou o script _atualizar-pacotes.sh_ para adicionar automaticamente os pacotes que estão no diretório _temp_.

h3. Assinando pacotes deb

Este não é um procedimento obrigatório, mas é bastante simples de ser feito se for desejado, basta executar o comando abaixo para cada pacote, substituindo a id da chave GPG e o nome do pacote.

<pre>
dpkg-sig -k <GPG_KEY_ID> --sign builder <PACOTE>
</pre>

*OBS*: Na maioria das distribuições que usam pacotes debian, o dpkg/apt não verifica a assinatura dos pacotes quando os está instalando, mesmo que eles estejam assinados. Essa checagem pode ser ativada no arquivo _/etc/dpkg/dpkg.cfg_, apenas removendo ou comentando a linha _no-debsig_.

Para verificar as assinaturas de um pacote, execute o seguinte comando:

<pre>
dpkg-sig --verify <PACOTE>
</pre>

h3. Adicionando o repositório criado ao apt

Para que os pacotes do nosso repositório tenham prioridade sobre os pacotes da distribuição, nosso repositório deve ser adicionado no topo do arquivo _sources.list_, pois se houver o mesmo pacote com a mesma versão no nosso repositório e no repositório oficial da distribuição, o pacote escolhido para ser instalado será aquele que está no repositório que aparece primeiro no arquivo _sources.list_.

Devemos adicionar a seguinte linha ao topo do arquivo _/etc/apt/sources.list_:

<pre>
deb http://subdomain.example.org precise main
</pre>

E em seguida importar a chave pública do repositório com o seguinte comando:

<pre>
wget -q -O - http://subdomain.example.org/example@example.org.gpg.key | apt-key add -
</pre>


h3. Comandos úteis

*OBS:* Os comandos devem ser executados de dentro do diretório base do repositório (onde estão os diretórios _conf_, _db_, _dists_, _pool_), ou a base do repositório deve ser informada utilizando o parâmetro *-b*, por exemplo:

<pre>
$ reprepro -b /var/www/repo ls <pacote>
</pre>


*Mostrar informaçõe sobre um pacote:* 

<pre>
$ reprepro ls <pacote>
</pre>

*Listar todos os pacotes de uma distribuição:*

<pre>
$ reprepro list <distribuição>
</pre>

*Listar todos os pacotes de todos os repositórios:*

<pre>
$ reprepro dumpreferences
</pre>

*Remover um pacote do repositório*

<pre>
$ reprepro remove <distribuição> <pacote>
</pre>

*Adicionar um pacote manualmente ao repositório*

<pre>
$ reprepro -V includedeb <distribuição> <caminho_pacote>
</pre>

h1. Referências

"Creating your own Signed APT Repository and Debian Packages":http://blog.jonliv.es/2011/04/26/creating-your-own-signed-apt-repository-and-debian-packages/
"reprepro oficial":http://mirrorer.alioth.debian.org
"reprepro for new packages":http://wiki.debian.org/HowToSetupADebianRepository#reprepro_for_new_packages
"Reprepro - wikimedia":https://wikitech.wikimedia.org/wiki/Reprepro
"Create a smart debian repository with reprepro":http://www.sileht.net/create-a-smart-debian-repository-with-reprepro
"Building a Private PPA on Ubuntu":http://inodes.org/2009/09/14/building-a-private-ppa-on-ubuntu/