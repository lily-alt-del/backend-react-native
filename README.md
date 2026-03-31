### Como rodar o backend de exemplo

- Criar o banco de dados "aulareactnative" via workbench
- Criar o arquivo .env igual ao sample
- Instalar com npm i
- Criar o schema do banco: npx prisma db push
- Criar funções com generate: npx prisma generate
- Rodar o projeto: npm run dev
- Abrir banco de dados pelo prisma no navegador: npx prisma studio