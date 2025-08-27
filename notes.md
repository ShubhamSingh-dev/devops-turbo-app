### STeps to build a turborepo/monorepo and deploy it in aws

```
> npx create-turbo@latest ( use pnpm)
  * use only one nextjs folder in apps folder 
  * make http-server and ws server
```
```
> As all the backend would require prisma we donot individually use prisma in all folder but in package only : prisma folder
 * npm init -y
 * npx tsx init (extended typecsript config , added devDependecy of Type-config)
 * pnpm add prisma
 * npx prisma init
 * added very basic schema in schema.prisma
 * get db from neon.tech  

 * Then migrate database using npx prisma migrate dev
 * then we will generate our tables 
```

```
Note : once prisma created we have to export it to apps > app & ws & http 
* how , by doing src > index.ts > export our client
* then in package.json exports ./client to use in apps  
* and then import it in any folder you want to use ,once imported add dependency in .json file 
* then do a global pnpm install

```