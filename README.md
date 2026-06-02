# Como criar um EC2 de modo free

* descrever o que é o EC2 da AWS.

* Informar o que é Instâncias.

## **Executando uma instância**

 Pesquise EC2:

1. **Nome e tags** - Informar um nome para a instância

2. **Imagens de aplicação** - Escolher qual sistema operacional deseja executar na sua EC2.

3. **Tipo de instância** - Escolha o hardware para sua instância (se atentar aos tipos qualificados para o nível gratuíto)

4. **Par de chaves** - Para fazer login seguro em sua instância com um par de chaves.
    * Um par de chaves é um conjunto de credenciais de segurança que você usa para provar sua identidade ao se conectar à instância.
    * A chave pública está na instância e a chave privada está em seu computador.
    * Escolha Criar novo par de chaves e certifique-se de baixar e armazenar com segurança a chave privada.
    * selecione o par de chaves no menu suspenso Nome do par de chaves.
    * Colocar o nome e criar, deixar o padrão já selecionado.

5. **Configuração de rede** - Configuração do conjunto de regras de firewall que controlam o tráfego para sua instância.
    * Para se conectar via SSH do seu computador local à sua instância, você precisa de uma regra que permita o tráfego SSH do seu computador local.
    * **Dica**: o endereço IP do seu computador local poderá mudar com o tempo se o provedor de serviços de Internet usar atribuição dinâmica de IP.
    * Para as instâncias de teste, não há problema em permitir o tráfego de qualquer endereço IP (0.0.0.0/0) para que você possa se conectar sempre, mesmo que seu endereço IP mude.
    * Permitir tráfego SSH de qualquer lugar (0.0.0.0) marcada e escolha Avançar.

6. **Configuração de armazenamento** - Foi deixaro 1 volume de 100 Gb sem alteração do tipo

7. **Resumo da instância criada**
![Resumo da instância](Resumo da instância.png)
