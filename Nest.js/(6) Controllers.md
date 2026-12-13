We keep logic related to request and response in **controllers**.
<br> To create controller, run the following command:

```
nest g controller [controller_name]
```

This command creates 2 files, and update 1 inside **[controller_name/module_name]** directory which is inside **src** folder:
- **[controller_name].controller.spec.ts** which is a test file.
- **[controller_name].controller.ts** whcih is our main controller file and this is how it looks like

```
import { Controller } from '@nestjs/common';

// '@Controller' is registered in 'controllers' array of the module.
@Controller('auth') // For every new route, this prefix will be applied. Which means the routes will be like this: /auth/route-name.
export class AuthController {}
```

- **[module_name/controller_name].module.ts** is updated and it now mention the newly created controller to **controllers** key inside **@Module** decorator.

```
@Module({
  controllers: [AuthController]
})
```