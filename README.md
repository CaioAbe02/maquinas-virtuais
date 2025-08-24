# Desafio DIO: Criação de Máquina Virtual no Azure

## 1. Introdução

Este projeto faz parte do Lab de Máquinas Virtuais da GFT Start #7 .NET. O objetivo foi aplicar os conceitos de computação em nuvem, especificamente a criação e configuração de uma Máquina Virtual (VM), utilizando o Microsoft Azure. O foco principal foi documentar o processo técnico de forma clara e estruturada.

## 2. Processo de Criação da Máquina Virtual

Os passos a seguir detalham a criação de uma VM no Portal do Azure.

### Passo 1: Configurações Básicas

* **Grupo de Recursos:** `rg-dio-lab-gft`
* **Nome da Máquina Virtual:** `vm-lab-gft-dotnet-01`
* **Região:** `(Brazil) South` (Sul do Brasil), escolhida pela proximidade geográfica para menor latência.
* **Imagem (Sistema Operacional):** `Windows Server 2022 Datacenter - x64 Gen2`
* **Tamanho:** `Standard_B1s` (1 vCPU, 1 GiB de memória), um tamanho econômico e adequado para fins de estudo.
* **Nome de Usuário e Senha:** Foi criado o usuário `diouser` e uma senha segura, seguindo as diretrizes do Azure.

### Passo 2: Configurações de Rede

* **Rede Virtual (VNet):** `vnet-lab-gft-dotnet`, criada automaticamente pelo Azure.
* **Sub-rede:** `default` (10.0.0.0/24)
* **IP Público:** Um novo endereço de IP público foi criado e associado à VM para permitir o acesso externo.
* **Portas de Entrada:** Foi liberada a porta `3389 (RDP)` para permitir a Conexão de Área de Trabalho Remota.

### Passo 3: Revisão e Criação

* Antes de finalizar, a tela de revisão e criação foi utilizada para validar todas as configurações aplicadas. O custo estimado por hora foi verificado para garantir que estava dentro do esperado para um ambiente de laboratório. Após a validação, a implantação foi iniciada.

### Passo 4: Acesso e Conexão com a VM

* Após a conclusão da implantação (deploy), a conexão foi realizada com sucesso.
* O processo foi:
    1.  Navegar até a página da Máquina Virtual no portal do Azure.
    2.  Clicar na opção "Conectar".
    3.  Baixar o arquivo de conexão RDP.
    4.  Executar o arquivo e inserir as credenciais (`diouser` e a senha definida) para acessar a área de trabalho do Windows Server.

## 3. Conclusão e Reflexões

Este laboratório me permitiu consolidar o conhecimento teórico sobre Máquinas Virtuais do Azure. A experiência de criar uma VM do zero, configurando recursos como rede e segurança, foi fundamental para entender a importância de cada parâmetro. A documentação do processo no GitHub foi uma excelente forma de fixar o aprendizado e praticar uma habilidade essencial no desenvolvimento profissional.

---