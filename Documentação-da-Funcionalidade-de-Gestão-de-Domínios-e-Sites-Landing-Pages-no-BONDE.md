O **BONDE** oferece uma funcionalidade de **Gestão de Domínios e Sites Landing Pages** que permite aos usuários gerenciar domínios e configurar sites de maneira simples e eficiente. Este documento explica como você pode adicionar e gerenciar domínios no BONDE, tanto com o gerenciamento de DNS interno quanto externo.

## 1. Adicionando um Novo Domínio

Para adicionar um novo domínio ao BONDE, siga os passos abaixo:

1. **Acesse a seção de Gestão de Domínios**: Dentro do BONDE, navegue até a área de **Gestão de Domínios**.
2. **Adicione um Novo Domínio**: Clique no botão "Adicionar Domínio" e insira o domínio que deseja gerenciar.
3. **Escolha o Tipo de Gerenciamento de DNS**: Você terá duas opções:
   - **Gerenciar DNS Internamente**: O BONDE cuidará de todas as configurações de DNS.
   - **Gerenciar DNS Externamente**: Você mesmo configurará o DNS no serviço onde o domínio foi registrado.

A seguir, detalhamos cada uma dessas opções.

---

## 2. Gerenciamento de DNS Internamente

Quando você escolhe gerenciar o DNS internamente no BONDE, o processo é simplificado e o BONDE cuida de todas as configurações técnicas. Veja como funciona:

### 2.1 Configuração Inicial
- **Name Servers**: Após escolher o gerenciamento interno, o BONDE gerará automaticamente os **Name Servers** (servidores DNS) no Route53 (serviço da AWS). Esses Name Servers serão exibidos para você.
- **Configuração no Registrador do Domínio**: Você precisará configurar esses Name Servers no serviço onde o domínio foi registrado (por exemplo, GoDaddy, Registro.br, etc.). Isso permitirá que o BONDE gerencie o DNS do seu domínio.

### 2.2 Verificação da Configuração
- Após configurar os Name Servers no registrador do domínio, o BONDE verificará automaticamente se a configuração está correta.
- Assim que a configuração for validada, a interface de **Gestão de DNS** será habilitada para o seu domínio.

### 2.3 Gestão de DNS no BONDE
- Na interface de Gestão de DNS, você poderá criar e gerenciar registros DNS, como:
  - **Registros A**: Para apontar o domínio ou subdomínios para um endereço IP.
  - **Registros CNAME**: Para criar aliases de domínios ou subdomínios.
  - **Registros MX**: Para configurar servidores de e-mail.
  - **Registros TXT**: Para adicionar informações textuais, como verificações de domínio.
  - **Registros AAA**: Para suporte a IPv6.

### 2.4 Configurações Internas Automáticas
- Após a configuração do DNS, o BONDE fará automaticamente:
  - **Apontamento no Route53**: O domínio será apontado para o IP do servidor do BONDE.
  - **Configuração no Traefik**: Serão adicionadas regras no Traefik para gerar **Certificados SSL Wildcard** (que cobrem o domínio principal e todos os subdomínios).
  - **Geração de Certificados SSL**: Os certificados são gerados e validados usando uma estrutura integrada de **Traefik + LetsEncrypt + DNS Challenge** (com Route53).

### 2.5 Criação de Campanhas
- Com todas as configurações concluídas, você poderá criar **Campanhas** usando:
  - **Domínio Principal**: Exemplo: `seudominio.com`.
  - **Subdomínios**: Exemplo: `campanha.seudominio.com`.
- Tudo isso de forma instantânea, sem necessidade de configurações adicionais.

---

## 3. Gerenciamento de DNS Externamente

Se você preferir gerenciar o DNS externamente (por exemplo, no serviço onde o domínio foi registrado), o BONDE ainda oferece suporte, mas com algumas limitações. Veja como funciona:

### 3.1 Configuração Inicial
- **Cadastro do Domínio**: Ao adicionar o domínio, o BONDE fornecerá um **endereço IP** que você deverá configurar no seu serviço de DNS externo.
- **Configuração do Registro A**: No seu serviço de DNS, crie um registro **A** apontando para o IP fornecido pelo BONDE.

### 3.2 Verificação da Configuração
- O BONDE verificará automaticamente se o registro **A** foi configurado corretamente.
- Após a validação, o domínio estará pronto para uso.

### 3.3 Configurações Internas Automáticas
- O BONDE fará automaticamente:
  - **Configuração no Traefik**: Será adicionada uma regra no Traefik para gerar um **Certificado SSL de domínio único**.
  - **Geração de Certificados SSL**: Os certificados são gerados e validados usando uma estrutura integrada de **Traefik + LetsEncrypt + TLS Challenge** (via HTTPS).

### 3.4 Criação de Campanhas
- Com todas as configurações concluídas, você poderá criar **Campanhas** usando apenas o **domínio principal** (exemplo: `seudominio.com`).
- **Subdomínios não são suportados** nesse modo de gerenciamento externo.

---

## 4. Resumo das Diferenças entre Gerenciamento Interno e Externo

| **Funcionalidade**               | **Gerenciamento Interno**                          | **Gerenciamento Externo**                     |
|----------------------------------|---------------------------------------------------|-----------------------------------------------|
| **Configuração de DNS**          | Gerenciado pelo BONDE                             | Gerenciado pelo usuário no serviço externo    |
| **Name Servers**                 | Fornecidos pelo BONDE (Route53)                   | Não aplicável                                 |
| **Registros DNS**                | Gerenciados na interface do BONDE                 | Configurados manualmente pelo usuário         |
| **Certificados SSL**             | Wildcard (cobre domínio e subdomínios)            | Domínio único                                 |
| **Criação de Campanhas**         | Domínio principal e subdomínios                   | Apenas domínio principal                      |
| **Complexidade**                 | Simplificada, ideal para usuários não técnicos    | Requer conhecimento básico de DNS             |

---

## 5. Conclusão

A funcionalidade de **Gestão de Domínios e Sites Landing Pages** do BONDE foi projetada para oferecer flexibilidade e facilidade de uso, atendendo tanto usuários que preferem gerenciar o DNS internamente quanto aqueles que optam por gerenciá-lo externamente. Com configurações automáticas e suporte a certificados SSL, o BONDE garante que suas campanhas estejam sempre seguras e prontas para uso.

Se você tiver alguma dúvida ou precisar de ajuda, nossa equipe de suporte está à disposição para auxiliá-lo.

---

**BONDE** - Simplificando a gestão de domínios e campanhas para você! 🚀