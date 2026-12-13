We keep business logic in **service**.
<br> To create service, run the following command:

```
nest g service [service_name]
```

This command creates 2 files, and update 1 inside **[service_name/module_name]** directory which is inside **src** folder:
- **[service_name].service.spec.ts** which is a test file.
- **[service_name].service.ts** whcih is our main service file and this is how it looks like

```
import { Injectable } from '@nestjs/common';

// '@Injectable' is registered in 'providers' array of the module.
@Injectable()  // this decorator means that the class is going to be injected into the module.
export class AuthService {}

```

- **[module_name/service_name].module.ts** is updated and it now mention the newly created service to **providers** key inside **@Module** decorator.

```
@Module({
  controllers: [AuthController],
  providers: [AuthService]
})
```