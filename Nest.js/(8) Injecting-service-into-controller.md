To inject **service** into **controller**, first, import the **service** to the **controller**.

```
import { AuthService } from './auth.service.js';
```

You then need to define an attribute inside the class.

```
export class AuthController {
    authService: AuthService;
}
```

Then create a **constructor** inside controller class. After that pass an argument to the **constructor** whose type is the **service_name** you recently imported. Then assign the value of an argument to the attribute

```
export class AuthController {
    constructor(authService: AuthService) {
        this.authService = authService;
    }
}
```

Then you can call any method/attribute of the service inside the class as:

```
export class AuthController {
    register() {
        const result = this.authService.registerUser();
        return result;
    }
}
```

The sample code is written below:

```
import { Controller, Post } from '@nestjs/common';
import { AuthService } from './auth.service.js';

@Controller('auth')

export class AuthController {
    authService: AuthService;

    constructor(authService: AuthService) {
        this.authService = authService;
    }

    @Post('register')
    register() {
        const result = this.authService.registerUser();
        return result;
    }
}
```

The shorthand version for injecting **service** into the **controller** is by simply defining **constructor** and mentioning **access modifiers** of the argument:

```
constructor(private readonly authService: AuthService) {}
```

- Here, **private** is the *access modifier*
- And, **readonly** prevents it from being reassigned later

The sample code for the shorthand version looks like:

```
import { Controller, Post } from '@nestjs/common';
import { AuthService } from './auth.service.js';

@Controller('auth')

export class AuthController {
    constructor(private readonly authService: AuthService) {}

    @Post('register')
    register() {
        const result = this.authService.registerUser();
        return result;
    }
}
```