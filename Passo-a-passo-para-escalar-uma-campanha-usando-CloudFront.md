
![](https://github.com/nossas/campaigns-cloudfront/blob/main/cloudfrontmap.png)

## **Criar ou Escolher a instância EC2:**

- Para rodar o proxy da campanha com o deno, [criamos uma instância](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Instances:instanceState=running)
 na AWS EC2 com configurações básicas:

![](https://github.com/nossas/campaigns-cloudfront/blob/main/1.png)

- Plataforma: Ubuntu
- [Tipo de Instância](https://aws.amazon.com/pt/ec2/instance-types/) recomendada: as do tipo T, sobretudo a T4
- Ainda na criação da instância, se atentar a criar e fazer download do par de chaves de segurança
- Grupo de segurança: launch-wizard-4

Guardar **Endereço IPv4 público**, pois será usado posteriormente, bem como outras informações desse card

## **Conectar-se à instância EC2:**

- Se a instância escolhida foi criada por outra pessoa, significa que você não fez o download do arquivo .pem com as chaves, então você deve obtê-las no Bitwarden.
- Se a instância foi criada por você, lembre de colocar a chave como uma nota (Cofre -> Nota segura) no Bitwarden, para que outros devs tenham acesso.
- com o comando `$ ssh -i Downloads/nome-da-chave.pem ubuntu@numeroIpv4Publico`

conseguimos nos conectar à instância

### **Instalamos o deno para rodar o proxy:**

- sudo apt-get install unzip
- curl -fsSL https://deno.land/x/install/install.sh | sh
- Com o vim, nano ou outro editor, adicionamos o código do proxy, atualizando para o slug da campanha que precisa ser escalada:

```jsx
import { proxy } from "https://deno.land/x/oak_http_proxy@2.1.0/mod.ts";
import { Application, Router } from "https://deno.land/x/oak@v10.1.0/mod.ts";
import staticFiles from "https://deno.land/x/static_files@1.1.6/mod.ts";

const app = new Application();

app.use(async (ctx, next) => {
  await next();
  console.log(`${ctx.request.method} ${ctx.request.url}`);
});

app.addEventListener("error", (event) => {
  console.log("ERROR", event.error);
});

app.use(staticFiles("public"));

const router = new Router();
router.get("/", proxy("https://slug-da-campanha.bonde.org", {
    srcResHeaderDecorator(headers, req, res, proxyReq, proxyRes) {
	console.log('headers');      
	console.log(headers.delete("cache-control"));
      // delete headers[headers.indexOf("cache-control")]
      return headers;
    },
}));
app.use(router.allowedMethods());
app.use(router.routes());
await app.listen({ hostname: "0.0.0.0", port: 80 });
```

- Ainda conectados à instância, criamos a pasta public com a pasta dos arquivos js estáticos do webpage-public que foi obtido diretamente do container em /code/packages/webpage-client/.next/

`$ sudo scp -i nome-da-sua-chave.pem next.zip [ubuntu@](mailto:ubuntu@ec2-100-25-143-184.compute-1.amazonaws.com)DNS IPv4 público:/home/ubuntu/public/`

- Dentro da pasta public, portanto, teremos o arquivo next.zip que pode ser descompactado pelo comando *unzip next.zip, com isso, uma pasta next descompactada será criada.*
- Colocamos para rodar:

`sudo /home/ubuntu/.deno/bin/deno run --allow-net --allow-read index.ts`

## **Gerar o certificado:**

- No Serviço AWS Certificate Manager, criar um certificado para o domínio da campanha com validação DNS (utilizar as configurações padrão)
- Se atentar para incluir um domínio sem e um com o asterisco, como na imagem abaixo
- Acessar o certificado e clicar em Criar registros no Route53 para validar
![](https://github.com/nossas/campaigns-cloudfront/blob/main/certificate2.png)
![](https://github.com/nossas/campaigns-cloudfront/blob/main/2.png)

## **Configurar o CloudFront:**

- No serviço Cloudfront, criar uma nova distribuição com a origem na instância do proxy
- O Origin domain é o ***DNS IPv4 público da instância EC2** (é só olhar no card dela)*
- Configurar a opção **Default cache behavior→Viewer→Viewer protocol policy** para *Redirect HTTP to HTTPS*

![](https://github.com/nossas/campaigns-cloudfront/blob/main/3.png)

![](https://github.com/nossas/campaigns-cloudfront/blob/main/4.png)

### Gerenciar o tempo de permanência do conteúdo no cache (expiração)
Para garantir que a equipe de campanhas possa fazer alterações na página e que elas sejam refletidas em pouco tempo na página, precisamos diminuir o tempo em que o Cloudfront volta a fazer requisições à página para buscar novas atualizações de conteúdo. Para isso, na seção Cache **Key and origin requests**:
*selecionar a opção **Legacy cache settings** e Object caching -> **Customize**
*em seguida diminuir o TTL, em segundos. 
obs: No caso das páginas de campanhas, como é mostrado na imagem abaixo, alteramos pra **dois segundos**. Em páginas onde não há mudanças frequentes, é interessante permanecer com o TTL padrão para que a performance da página seja a maior possível.

![](https://github.com/nossas/campaigns-cloudfront/blob/main/cache.png)

- Configurar *Alternate domain name* para o domínio da campanha

![](https://github.com/nossas/campaigns-cloudfront/blob/main/5.png)

- Configurar o *Custom SSL certificate* para o certificado gerado na AWS

![](https://github.com/nossas/campaigns-cloudfront/blob/main/6.png)

## **Configurar domínio no Route53**

- Nas zonas hospedadas do Route53, editar o registro A para apontar para o CloudFront configurado
- Ativar o botão alias para distribuição do CloudFront e inserir o Distribution domain name obtido no Cloudfront

![](https://github.com/nossas/campaigns-cloudfront/blob/main/7.png)

### Referências:

[Amazon CloudFront - Rede de entrega de conteúdo - AWS](https://aws.amazon.com/pt/cloudfront/)

[Deno - A modern runtime for JavaScript and TypeScript](https://deno.land/)
