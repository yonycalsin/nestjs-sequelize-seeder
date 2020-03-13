<p align="center">
🌾 A simple extension library for nestjs sequelize to perform seeding.
</p>

## 🌐 Description

Under the hood, nestjs-sequelize-seeder makes use of the [nest framework](https://nestjs.com/), and you also need to install [nestjs](https://nestjs.com/), and [sequelize](https://docs.nestjs.com/techniques/database#sequelize-integration) !

## 📦 Integration

To start using it, we first install the required dependencies. In this chapter we will demonstrate the use of the seeder for nestjs.

You simply need to install the package !

```ts
// We install with npm, but you could use the package manager you prefer !
npm install -S nestjs-sequelize-seeder
```

## ▶️ Getting started

Once the installation process is complete, we can import the **SeederModule** into the root **AppModule**

```ts
import { Module } from '@nestjs/common';
import { SeederModule } from 'nestjs-sequelize-seeder';

@Module({
   imports: [
      SeederModule.forRoot({
         isGlobal: true, // Default: true
         logging: true, // Default: true
      }),
   ],
})
export class AppModule {}
```

The **forRoot()** method supports all the configuration properties exposed by the seeder constuctor . In addition, there are several extra configuration properties described below.

| name     | Description                                                              | type      |
| -------- | ------------------------------------------------------------------------ | --------- |
| isGlobal | If you want the module globally (**default: _true_** )                   | _boolean_ |
| logging  | Option to display or not, the log of each creation (**default: _true_**) | _boolean_ |

### Seeder

Sequelize implements the Active Record pattern. With this pattern, you use model classes directly to interact with the database. To continue the example, we need at least one seed. Let's define the User seed.

The decorator `Seeder` receives as parameter the unique values, this has to be added if you have in the table any column as unique !

```ts
@Seeder({
   unique: ['name'] // You can add more !
})
```

```ts
import { Seeder, OnSeederInit } from 'nestjs-sequelize-seeder';

@Seeder({
   unique: ['name'],
})
export class SeedUser implements OnSeederInit {
   autoCreated() {
      const data = [
         {
            name: 'Admin',
            age: 34,
            created_at: new Date().toISOString(),
         },
         {
            name: 'Editor',
            age: 25,
            created_at: new Date().toISOString(),
         },
      ];
      return data;
   }
}
```

Next, let's look at the **UsersModule:**

```ts
import { Module } from '@nestjs/common';
import { SeederModule } from 'nestjs-sequelize-seeder';
import { SeedUser } from 'src/seeds/user.seed';
import { ModelUser } from 'src/models/user.model';

@Module({
   imports: [
      SeederModule.forFeature([
         {
            model: ModelUser,
            schema: SeedUser,
         },
