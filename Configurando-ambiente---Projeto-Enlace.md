# Windows
## Arduino
1. Obtenha o instalador (Windows - Installer) do ambiente de desenvolvimento do Arduino no [site oficial](https://www.arduino.cc/en/Main/Software).

2. Execute o instalador arduino-*.*.*-windows.exe e siga os passos até a conclusão. Lembre-se de aceitar a instalação dos drivers USB (clicando em Instalar) caso apareça um aviso.

## Python3
1. Obtenha o instalador Python3 para Windows no [site oficial](https://www.python.org/downloads/)

2. Execute o instalador python-3.6.2.exe

3. Ao iniciar o instalador, selecione a opção _Add Python 3.* to Path_ para facilitar a utilização do Python3 futuramente. Continue a instalação normalmente e finalize.

4. Vamos atualizar o Gerenciador de módulos e dependências do Python3. Para isto, abra o Prompt de Comando (cmd.exe) e execute o seguinte comando

```` bash
pip install pip -U
````

ou,dependendo do ambiente :

```` bash
pip install pyserial
pip install construct
````

Se estiver tudo correto, você receberá a mensagem _Requeriment already up-to-date_

5. Para poder utilizar a comunicação Serial no Python3, será necessário instalar a biblioteca pyserial. Instalaremos também a biblioteca construct que auxilia na criação de blocos de datagrama.

```` bash
pip3 install pyserial
pip3 install construct
````

ou,dependendo do ambiente :+1: 

```` bash
pip install pyserial
pip install construct
````

# Ubuntu (Linux)

1. Instale o pip 

```` bash
sudo apt-get install python-pip
````

2. Obtenha os pacotes necessários : 

```` bash
sudo pip3 install pyserial
sudo pip3 install construct
````

ou,dependendo do ambiente :

```` bash
pip install pyserial
pip install construct
````

# OS X 10.11

1. Obtenha o instalador Python3 para OS X no [site oficial](https://www.python.org/downloads/)

2. Execute o instalador python-3.*.*-macosx10.6.pkg e conclua a instalação.

3. Vamos atualizar o Gerenciador de módulos e dependências do Python3. Abra o Terminal do OS X, e execute o seguinte comando

```` bash
pip3 install pip -U
````

Se estiver tudo correto, você receberá a mensagem _Requeriment already up-to-date_

4. Para poder utilizar a comunicação Serial no Python3, será necessário instalar a biblioteca pyserial. Instalaremos também a biblioteca construct que auxilia na criação de blocos de datagrama.

```` bash
pip3 install pyserial
pip3 install construct
````

by: Eduardo Marossi