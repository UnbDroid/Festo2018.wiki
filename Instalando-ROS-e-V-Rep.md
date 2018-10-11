## 1. Instalando ROS
Para instalar o ROS, é só seguir o passo a passo em [[http://wiki.ros.org/kinetic/Installation/Ubuntu]].

A versão utilizada foi a kinetic para o Ubuntu 16.04.

## 2. Instalando V-Rep
Abra o terminal e siga as instruções abaixo:

1. Entre na pasta de Downloads `cd ~/Downloads` e instale o arquivo comprimido de instalação
```
wget http://coppeliarobotics.com/files/V-REP_PRO_EDU_V3_5_0_Linux.tar.gz
```

2. Crie um diretório para os arquivos do V-Rep: 
```
mkdir -p ~/vrep
```

3. Extraia o arquivo tar.gz do V-Rep para o diretório criado:
```
tar xf V-REP_PRO_EDU_V3_5_0_Linux.tar.gz -C ~/vrep
```

4. Para executar o V-Rep, entre no diretório onde ele foi descompactado e execute o script:
```
cd ~/vrep/V-REP_PRO_EDU_V3_5_0_Linux`
./vrep.sh
```

## 3. Integrando V-Rep com o ROS

### 3.1. Definição das variáveis de ambiente do V-Rep

Nesta etapa, devemos adicionar uma variável de ambiente chamada VREP_ROOT com o caminho para a pasta do V-Rep:

1. Abra o arquivo .bashrc:
```
gedit ~/.bashrc
```

2. Adicione a linha de código seguinte no final do arquivo /.bashrc e feche o editor, lembrando-se de trocar o caminho no
comando abaixo pelo correspondente a sua instalação:
```
export VREP_ROOT=~/vrep/V-REP_PRO_EDU_V3_5_0_Linux
```

3. Carregue as variáveis de ambiente definidas no passo anterior:
```
source ~/.bashrc
```

4. Verifique que a variável está setada corretamente:
```
echo $VREP_ROOT
```

Se o caminho ~/vrep/V-REP_PRO_EDU_V3_5_0_Linux apareceu na saída padrão do terminal, siga em frente.

### 3.2. Instalação dos pré-requisitos

1. Instale os programas necessários:
```
sudo apt-get install -y build-essential git cmake xsltproc
```

2. Instale os pacotes para Python:
```
sudo apt-get install -y python-catkin-tools python-lxml \
python-tempita
```
### 3.3. Instalação do plugin para integrar o ROS ao V-Rep

1. Crie um workspace do catkin temporário, utilizando o comando mkdir:
```
mkdir -p /tmp/quickstart_ws/src
```

2. Acesse o diretório criado:
```
cd /tmp/quickstart_ws
```

3. Inicialize o workspace com o comando catkin init. Deve-se observar uma saída semelhante à da figura abaixo no terminal:
```
catkin init
```
![](https://github.com/UnbDroid/Festo2018/blob/master/ArquivosWiki/saida_cat_init.png)

4. Clone o RosInterface nesse workspace com o git. Verifique uma saída semelhante à da figura abaixo:
```
cd src/
git clone --recursive \
https://github.com/CoppeliaRobotics/v_repExtRosInterface.git
```
![](https://github.com/UnbDroid/Festo2018/blob/master/ArquivosWiki/saida_clone.png)

5. Construa o RosInterface no workspace que acabamos que criar. A saída no terminal deve ser semelhante à da figura abaixo:
```
catkin build
```
![](https://github.com/UnbDroid/Festo2018/blob/master/ArquivosWiki/saida_cat_build.png)

Caso haja algum erro nesta parte, instale os seguintes pacotes:
```
sudo apt-get install ros-kinetic-desktop-full ros-kinetic-brics-actuator ros-kinetic-tf2-sensor-msgs
```

6. Verifique que a biblioteca para integração do V-Rep com o ROS foi criada:
```
cd ../devel/lib/
ls
```

Você deve ver um arquivo chamado _libv_repExtRosInterface.so_.

7. Novamente, rode o comando source para que o console reconheça as mudanças. Desta vez, utilize o arquivo setup.bash present no workspace como parametro:
```
cd ..
source setup.bash
```

8. Por fim, copie a biblioteca na pasta do V-REP (caso seja necessário, sobrescreva o arquivo, veja imagem). A saída no terminal deve ser semelhante à figura:
```
cp -iv --remove-destination lib/libv_repExtRosInterface.so \
~/path/to/vrep/V-REP_PRO_EDU_V3_5_0_Linux
```
![](https://github.com/UnbDroid/Festo2018/blob/master/ArquivosWiki/saida_fig8.png)

### 3.4. Verificação da instalação correta do plugin

1. Abra um terminal e execute o comando roscore:
```
roscore
```

2. Abra outro terminal e inicie o V-Rep:
```
cd ~/vrep/V-REP_PRO_EDU_V3_5_0_Linux
./vrep.sh
```

3. Abra a cena rosInterfaceTopicPublisherAndSubscriber.ttt.


4. Aperte o botão de play para rodar a simulação. Caso as duas janelas flutuantes aparecam na simulação, a instalação do plugin funcionou e podemos prosseguir para a próxima etapa.

## 4. Instalação dos pacotes para o Robotino

1. Instale os pacote navigation e grid_map do ROS:
```
sudo apt-get install ros-kinetic-navigation* ros-kinetic-grid-map*
```

2. Execute os comandos abaixo para adicionar o repositório do Robotino:
```
sudo su
echo "deb http://packages.openrobotino.org/xenial xenial main"\
> /etc/apt/sources.list.d/openrobotino.list
sudo apt-get update
```

3.Execute os comandos abaixo para instalar a API2 do Robotino:
```
wget -qO - http://packages.openrobotino.org/keyFile | \
sudo apt-key add -
sudo apt-get install -y robotino-common robotino-api2
```