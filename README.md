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
npm install --save nestjs-sequelize-seeder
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
         disabled: false, // Default: false
         runOnlyIfTableIsEmpty: false, // Default: false
         connection: 'default', // Default: default
      }),
   ],
})
export class AppModule {}
```

The **forRoot()** method supports all the configuration properties exposed by the seeder constuctor . In addition, there are several extra configuration properties described below.

| name                  | Description                                                                                                                                             | type      |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| isGlobal              | If you want the module globally (**default: _true_** )                                                                                                  | _boolean_ |
| logging               | Option to display or not, the log of each creation (**default: _true_**)                                                                                | _boolean_ |
| disabled              | This option allows you to disable the whole module, it is very useful for production mode (**default: _false_**)                                        | _boolean_ |
| runOnlyIfTableIsEmpty | This option allows you to disable if the table is empty (**default: _false_**)                                                                          | _boolean_ |
| connection            | This option is to add the name of the connection, this is very important if you use several connections to different databases (**default: _default_**) | _string_  |

### Seeder

Sequelize implements the Active Record pattern. With this pattern, you use model classes directly to interact with the database. To continue the example, we need at least one seed. Let's define the User seed.

The decorator `Seeder` receives as parameter the unique values, this has to be added if you have in the table any column as unique !

```ts
@Seeder({
   model: ModelUser,
   unique: ['name'], // You can add more !
   // Here you can also add the following options, but those options only work for this seeder !
   disabled: false,
   logging: true,
   runOnlyIfTableIsEmpty: false
})
```

> `genSaltSync` and `hashSync` are imported from **bcryptjs**, tendra que install, you will have to install it independently !

```ts
import { Seeder, OnSeederInit } from 'nestjs-sequelize-seeder';
import { ModelUser } from 'src/models/user';
import { genSaltSync, hashSync } from 'bcryptjs';

@Seeder({
   model: ModelUser,
   unique: ['name', 'username'],
})
export class SeedUser implements OnSeederInit {
   run() {
      const data = [
         {
            name: 'Admin',
            username: 'admin',
            age: 34,
            password: 'admin_password',
         },
         {
            name: 'Editor',
            username: 'editor',
            age: 25,
            password: 'editor_password',
         },
      ];
      return data;
   }

   // This function is optional!
   everyone(data) {
      // Encrypting the password for each user !
      if (data.password) {
         const salt = genSaltSync(10);
         data.password = hashSync(data.password, salt);
         data.salt = salt;
      }

      // Aggregated timestamps
      data.created_at = new Date().toISOString();
      data.updated_at = new Date().toISOString();

      return data;
   }
}
```

Next, let's look at the **UserModule:**

```ts
import { Module } from '@nestjs/common';
import { SeederModule } from 'nestjs-sequelize-seeder';
import { SeedUser } from 'src/seeds/user.seed';

@Module({
   imports: [
      // Within an array!
