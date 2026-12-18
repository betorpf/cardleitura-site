# Site do CardLeitura

Site estático, sem etapa de build, para `https://cardleitura.betorpf.com.br`.

- `index.html`: landing page
- `privacidade/index.html`: política de privacidade, termos de uso, licenças e contato

## Antes de publicar

O contato em `privacidade/index.html` é `cardleitura@betorpf.com.br`; o alias precisa estar ativo. O nome do responsável deve ser o mesmo da conta no Play Console.

## Publicar no GitHub Pages

O repositório `betorpf.github.io` já usa o domínio `betorpf.com.br`, e cada repositório aceita um só domínio. Por isso, este site precisa de um repositório próprio.

1. Crie um repositório público (por exemplo, `cardleitura-site`) com o conteúdo desta pasta na raiz.
2. Em Settings > Pages, publique a partir da branch `main`, pasta `/ (root)`, e confirme o domínio `cardleitura.betorpf.com.br`.
3. No Registro.br, na zona DNS de `betorpf.com.br`, crie um registro CNAME: nome `cardleitura`, destino `betorpf.github.io`.
4. Quando o certificado sair, marque "Enforce HTTPS".

## No lançamento

Em `index.html`, troque "App Android em breve" pelo link da loja, que está no comentário ao lado.

As imagens dos cards vêm de `App/test/goldens/cards`. Se o endereço do QR code mudar no app, gere-as de novo.
