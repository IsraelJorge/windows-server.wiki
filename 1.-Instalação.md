1.Instalação
============

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/licencas-windows-server-2016.png"
      width="50%"
      alt=""
    />


1.1 Introdução
--------------

O Windows Server é um sistema operacional desenvolvido pela Microsoft, especificamente concebido para uso em servidores e infraestruturas de rede. Ele disponibiliza uma variedade de recursos avançados, incluindo compartilhamento de arquivos, serviços de diretório, virtualização e gerenciamento centralizado. Este sistema é amplamente adotado por organizações de diversos portes e é altamente compatível com uma ampla gama de aplicativos de terceiros. O Windows Server está disponível em diferentes edições, permitindo que as organizações escolham a versão que melhor se adapta às suas necessidades específicas. Em suma, é uma solução confiável para a hospedagem de serviços e aplicativos empresariais. Espero que este guia seja útil para você. Bons estudos!

1.2 Baixar o **.iso**
---------------------

Visite o [site oficial](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016) para baixar o arquivo .iso do Windows Server 2016. Vou utilizar a versão em Inglês (Estados Unidos) de 64 bits.

   <img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-1.png"
      width="50%"
      alt=""
   />


Espere até que o download seja finalizado para continuar com a instalação.

1.3 Criar uma máquina virtual no VirtualBox
-------------------------------------------

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-2.png"
      width="50%"
      alt=""
    />

Com o VirtualBox aberto basta clicar em **“Máquina -> Novo”**

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-3.png"
      width="50%"
      alt=""
    />

No próximo passo, deve-se selecionar um nome para o servidor, a pasta onde a máquina virtual será salva e o arquivo .iso que foi baixado anteriormente.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-4.png"
      width="50%"
      alt=""
    />

No passo seguinte é destinado a configuração do “Hardware” da máquina virtual, no meu caso estou utilizando 6GB de memória RAM e 6 núcleos de processamento, você pode escolher de acordo com as limitações da sua máquina.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-5.png"
      width="50%"
      alt=""
    />

Nesta etapa, define-se o tamanho do disco que será alocado para a máquina virtual. Novamente, você pode selecionar o tamanho conforme as limitações do seu hardware. Para o Windows Server 2016, é recomendado um tamanho mínimo de 50GB.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-6.png"
      width="50%"
      alt=""
    />

Ao final irá aparecer um resumo da configurações feitas, para prosseguir basta clicar em **“finalizar”**

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/Gif-configurando a rede.gif"
      width="50%"
      alt=""
    />

Antes de começar a instalação altere a configuração de rede de modo `NAT` para o modo `BRIGDE` e é aconselhável desconectar a máquina virtual da internet para tornar o processo mais rápido.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-7.png"
      width="50%"
      alt=""
    />

Depois de fazer as mudanças necessárias, clique no botão **"Iniciar"** para começar o processo de instalação.

1.4 Instalação do Windows Server 2016
-------------------------------------

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-8.png"
      width="50%"
      alt=""
    />

Para começar a instalação, na primeira tela que aparece selecione o idioma que deseja instalar, o formato de hora e moeda e o teclado ou método de entrada e então clique em "Next".

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-9.png"
      width="50%"
      alt=""
    />

Na próxima tela clique em "Install Now" para iniciar o processo de instalação.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-10.png"
      width="50%"
      alt=""
    />

Na tela de seleção do sistema operacional, selecione a opção "Windows Server 2016 Standard Evaluation (Desktop Experience)" para instalar a versão padrão com interface gráfica.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-11.png"
      width="50%"
      alt=""
    />

Aceite os termos para continuar.

 <div style="display: flex; gap: 10px">
      <div>
        <img
          src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-12.png"
          style="width: 50%"
          width="50%"
          alt=""
        />
      </div>
      <div>
        <img
          src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-13.png"
          style="width: 50%"
          width="50%"
          alt=""
        />
      </div>
    </div>

Escolha o tipo de instalação "Custom: Install Windows only (advanced)" para fazer uma instalação personalizada e prossiga clicando em "Next".

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-14.png"
      width="50%"
      alt=""
    />

Aguarde enquanto o Windows Server é instalado no disco que você escolheu. Uma vez concluída a instalação, o sistema será reiniciado automaticamente. Aguarde enquanto o Windows Server realiza as configurações iniciais.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-15.png"
      width="50%"
      alt=""
    />

Na etapa de configuração do usuário e senha, digite o nome de usuário ea senha desejados e depois clique em "Finish" para finalizar

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-16.png"
      width="50%"
      alt=""
    />

Como eu estou utilizando o Linux, ao clicar `Ctrl + Alt + Del` é a minha máquina real que responde a esse comando, por isso tive que clicar em "Entrada" no menu superior, depois em "Teclado" e por fim em "Inserir Ctrl-Alt-Del".

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-17.png"
      width="50%"
      alt=""
    />

Entre com a senha escolhida dois passos atrás.

<img
      src="https://github.com/IsraelJorge/windows-server/blob/main/assets/imagem-18.png"
      width="50%"
      alt=""
    />

Feito, a instalação está finalizada. Agora você está na área de trabalho do Windows Server.