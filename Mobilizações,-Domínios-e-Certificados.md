## Mobilizações

Modelo de site no qual todo o conteúdo fica organizado em seções localizadas em uma mesma página. É uma estrutura simples e eficiente que costuma oferecer uma boa experiência de navegação aos usuários, focada em uma ação específica como formulário, pressão, doação, entre outros.

## Domínios

Nossa arquitetura precisa definir um primeiro ponto de acesso, e pra isso usamos o domínio principal `bonde.org` sendo primordial o gerenciamento do **DNS**, um sistema que traduz nomes de domínio legíveis para humanos em endereços IP, que são compreendidos por máquinas.

Considere a seguinte estrutura:



-------

Gestão do DNS: Interna ou Externa

**Interna**
Criar campanhas em subdomínios com tempo de resposta 0

- Depende de um servidor DNS (Route 53)
- Gerar certificados a partir de desafios DNS x LetsEncrypt
- Depois que cadastrou o DNS, criasse a regra no Traefik para gerar certificados Wildcards que são * e criasse os registros no DNS Wildcards. Ex. meurio.org.br apontando pro IP e *.meurio.org.br apontando pro IP

**Externo**

Criar campanhas em subdomínios exigem tempo de propagação

- Depende de configurações manuais por parte do usuário sempre que criar uma campanha
- Gera certificados a partir de desafios TLS x LetsEncrypt
- Depois que cadastrou o IP ou CNAME??, criasse a regra no Traefik para gerar o certificados raiz que são regras especificas de domínio. Ex. campanha.minhasampa.org.br apontando pro IP/CNAME