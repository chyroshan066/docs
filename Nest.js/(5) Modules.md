We can create module using the following command:

```
nest g module [module_name]
```

This command creates **[module_name]** folder inside **src** directory, inside which it contains **[module_name].module.ts** file.
<br> This is what the newly created module.ts files look like:

```
import { Module } from '@nestjs/common';

@Module({})
export class AuthModule {}
```

It also updates the root module i.e; **app.module.ts**. The newly created module is mentioned in **imports** of **@Module** deocrator.

```
import { Module } from '@nestjs/common';
import { AppController } from './app.controller.js';
import { AppService } from './app.service.js';
import { AuthModule } from './auth/auth.module.js';

@Module({
  imports: [AuthModule],
  controllers: [AppController],
  providers: [AppService],
})
// All other created modules are registered under app module
export class AppModule {}
```

All other created modules are registered under **app.module.ts**