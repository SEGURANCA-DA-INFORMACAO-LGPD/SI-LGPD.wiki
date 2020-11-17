### Esta wiki tem o objetivo de descrever e detalhar a motivação, o escopo e as tecnologias deste projeto.

<p>
  :point_right: <a href="https://sakavault.netlify.app">Acesse a interface</a> 
  </p>

## Preparação do ambiente (Frontend):
<a href="https://github.com/SEGURANCA-DA-INFORMACAO-LGPD/sakavault_app/tree/master/frontend"> Clique aqui para visualizar o código do frontend </a>
<p>

## Configurações
#### 1 - Pré-requisitos
 - NodeJS
 - Npm

#### 1.1 - Instruções de instalação

###### Ubuntu
```bash
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```

###### MacOS
```bash
https://nodejs.org/dist/latest-v12.x/
node-v12.19.0.pkg
```

###### Windows
 - https://nodejs.org/download/release/latest-v12.x/

Escolha a versão que corresponde ao seu S.O.
 - x64: node-v12.19.0-x64.msi
 - x32: node-v12.19.0-x86.msi

###### Usando [Chocolatey](https://chocolatey.org/):
```bash
cinst nodejs.install
```
###### Usando [Scoop](https://scoop.sh/):
```bash
scoop install nodejs
```

#### 2 - Baixando o projeto
Baixe e extraia o arquivo em uma pasta de fácil acesso.
- [Download](https://github.com/SEGURANCA-DA-INFORMACAO-LGPD/sakavault_app/archive/master.zip)

#### 3 - Instalando as dependências
Abra o terminal e entre na pasta do projeto: 
```bash
cd caminho/do/projeto/
```

Dentro da pasta do projeto execute o comando para instalar as dependências:
```bash
npm install
```

#### 4 - Configurações finais e execução 
###### 4.1 - Criar o arquivo .ENV
Dentro da pasta do projeto, criar um arquivo <code>.env</code> e copie e cole a configuração abaixo dentro do arquivo <code>.env</code>.
```bash
REACT_APP_API_URL=https://sakavault-api.herokuapp.com/api
```

###### 4.2 - Rodando o projeto
Ainda no terminal dentro da pasta do projeto execute os seguintes comandos:
```bash
Para aumentar o limite de inotify watchers para o usuário do sistema:
sudo sysctl -w fs.inotify.max_user_watches=524288

Tornar permanente a configuração, edite o arquivo:
sudo nano /etc/sysctl.d/10-user-watches.conf

Adicione o conteúdo:
fs.inotify.max_user_watches = 524288

Rode o projeto:
npm run start
```

###### 4.3 - Visualização
Depois de executar o comando, acesse url da aplicação:
- http://localhost:3000 

#### 5 - Demonstração
Aplicação hospedada:
- https://sakavault.netlify.app


## Mais código fonte:
<p>
<li> <a href="https://github.com/SEGURANCA-DA-INFORMACAO-LGPD/sakavault_api"> SakaVault API </a>
<li> <a href="https://github.com/SEGURANCA-DA-INFORMACAO-LGPD/sakavault_app"> SakaVault App </a>
</p>


## Requisitos do sistema: 
<p align="left">
  <a href="https://github.com/SEGURANCA-DA-INFORMACAO-LGPD/SI-LGPD/wiki/Requisitos-Funcionais">
  <img alt="Requisitos Funcionais" src="https://user-images.githubusercontent.com/45819790/96163363-30e22900-0ef0-11eb-81c0-3e64724a22b5.png" height="60px" style="max-width:100%;"> </a>                                                                                                                                         
  <a href="https://github.com/SEGURANCA-DA-INFORMACAO-LGPD/SI-LGPD/wiki/Requisitos-não-Funcionais">
  <img alt="Requisitos Não Funcionais" src="https://user-images.githubusercontent.com/45819790/96163369-32135600-0ef0-11eb-803c-7455de830724.png" height="60px" style="max-width:100%;"> </a>                                                                                                                                         
</p>

## Dúvidas: 
Caso ainda fique alguma dúvida sobre o projeto, entre em contato com um dos team members abaixo:

<p display="inline-block">
 <img alt="Eduardo Maia" src="https://user-images.githubusercontent.com/45819790/96168324-f16b0b00-0ef6-11eb-8cc2-2e14585ab1ce.GIF" height="50px" style="max-width:100%;"> <a href="https://github.com/emaiax">Eduardo Maia </a>
<img alt="Rafael Plínio" src="https://user-images.githubusercontent.com/45819790/96168313-efa14780-0ef6-11eb-8fbf-6a173717f481.PNG" height="50px" style="max-width:100%;"> <a href="https://github.com/racpsjcsp">Rafael Plínio </a> <img alt="Luan Satiro" src="https://user-images.githubusercontent.com/45819790/96168272-e7490c80-0ef6-11eb-8dad-db69621f3270.GIF" height="50px" style="max-width:100%;"> <a href="https://github.com/LuanSatiro">Luan Satiro </a> <img alt="Pedro Fernandes" src="https://user-images.githubusercontent.com/45819790/96171573-79ebaa80-0efb-11eb-9eec-8ede73337cee.GIF" height="50px" style="max-width:100%;"> 
<a href="https://github.com/pedrohcf3141">Pedro Fernandes </a>

<img alt="Davi Andrade" src="https://user-images.githubusercontent.com/45819790/96168227-da2c1d80-0ef6-11eb-8408-95b9f39c09cd.GIF" height="50px" style="max-width:100%;"> <a href="https://github.com/DaviRamosAndrade">Davi Andrade </a> <img alt="Carol Nunes" src="https://user-images.githubusercontent.com/45819790/96168186-ca143e00-0ef6-11eb-9c1f-8e8aa6a8bee4.GIF" height="50px" style="max-width:100%;"> <a href="https://github.com/carolinenunes">Carol Nunes</a> <img alt="Débora Cristina" src="https://user-images.githubusercontent.com/45819790/96170571-2462ce00-0efa-11eb-98b3-68ceb4240d16.GIF" height="50px" style="max-width:100%;"> <a href="https://github.com/santosdeboracristina">Débora Cristina</a>                                                                                                      
</p>