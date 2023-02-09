# Passo a passo para escalar uma campanha usando CloudFront

![cloudfront map](https://github.com/nossas/campaigns-cloudfront/blob/main/cloudfront.png)

## Criar ou Escolher a instância EC2:

* Para rodar o proxy da campanha com o deno, [criamos uma instância](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Instances:instanceState=running) na AWS EC2 com configurações básicas:
![](https://github.com/nossas/campaigns-cloudfront/blob/main/doc1.png)

* Plataforma: Ubuntu
* [Tipo de Instância](https://aws.amazon.com/pt/ec2/instance-types/) recomendada: as do tipo T, sobretudo a T4
* Ainda na criação da instância, se atentar a criar e fazer download do par de chaves de segurança
* Grupo de segurança: launch-wizard-4
* Guardar Endereço IPv4 público, pois será usado posteriormente, bem como outras informações desse card

## Conectar-se à instância EC2:
* Se a instância escolhida foi criada por outra pessoa, significa que você não fez o download do arquivo .pem com as chaves, então você deve obtê-las no Bitwarden.
* Se a instância foi criada por você, lembre de colocar a chave como uma nota (Cofre -> Nota segura) no Bitwarden, para que outros devs tenham acesso. 
* com o comando `$ ssh -i Downloads/nome-da-chave.pem ubuntu@numeroIpv4Publico` conseguimos nos conectar à instância

