Desde o início da cultura de Monitoramento e a da imersão da equipe de tecnologia do NOSSAS, que foi voltada a discutir manutenção, encontramos uma necessidade de otimizar nossas aplicações para ter maior controle dos recursos alocados em cada parte funcional do sistema.

Essa arquitetura de sistema já foi debatida diversas vezes entre a equipe e aqui iremos atuar na parte funcional denominada Sites.

Sites são aplicações web que precisam responder a um endereço na internet e renderizar uma página HTML, podemos usar um CMS open-source ou até mesmo criarmos a aplicação web para tal processamento, o mais importante dessa parte funcional são suas camadas que definem suas características.

![image](https://github.com/user-attachments/assets/96a272de-29e0-4e80-9f90-b42b3adb63e3)

Vamos descrever cada ferramenta dentro dessa parte funcional:

- **Servidor DNS**: Usamos o serviço Route53 da Amazon, com isso é possível gerenciar o domínio comprado em qualquer loja como Registro.br e GoDaddy internamente, basta configurar os Nome de Servidores (NS) gerados no Route53 para que um novo domínio passe a ser gerenciado pela nossa tecnologia.
- **Instância VPS**: Instância VPS são máquinas virtuais onde instalamos nossas aplicações, atualmente usamos Instâncias da Amazon com o serviço EC2, mas pra esse conceito a empresa que compramos a instância VPS é indiferente o que precisamos mesmo é um IP que não irá mudar e seja público (porta 80 e 443 liberada) pois é usando desse IP que iremos fazer o roteamento no Servidor DNS.
- **Docker**: O Docker somado ao Docker Compose serve para orquestrar nossas aplicações internas do servidor, podemos usar de outras estratégias para disponibilizar nossas aplicações, mas iremos manter o Docker pela facilidade de aprendizado e manutenção.
- **Traefik + Etcd**: O Traefik é a primeira aplicação que irá responder a conexões na Instância VPS feitas na porta 80 e 443, ele tem a responsabilidade de direcionar essas conexões através da rede interna do Docker a uma outra aplicação atuando como um Proxy. Além de configurações básicas que o Traefik carrega a partir das definições de um arquivo docker-compose.yml ele usa o Etcd para carregar configurações dinâmicas e essa combinação permite criarmos rotas de maneira automatizada e programática.
- **Aplicações Web**: São aplicações que respondem com uma página HTML a partir de uma solicitação do navegador. Nessa ilustração acima temos 3 diferentes aplicações que podem responder com páginas HTML, BONDE (Público), DjangoCMS e Wordpress, é importante elucidar que cada aplicação tem sua maneira de renderizar páginas HTML, mas todas usam o endereço requisitado para saber quais dados deve usar para renderizar sua página HTML.

## Migrando Sites para um servidor dedicado

TODO: