To inject and use one **service** into another, we first need to export that **service** from its **module**. This could be done by passing the **service** as an array into the **exports** key of **Module** decorator as:

```
@Module({
  providers: [UserService],
  exports: [UserService],
})
```

Then we need to import the exported **module** into the **module.ts** file whose **service** requires it. This could be done by passing the **module** as an array into the **imports** key of **Module** deocrator as;

```
@Module({
  imports: [UserModule],
  providers: [AuthService]
})
```

After that create a **constructor** inside the **service** which requires the **imported service** and call the **method**:

```
import { UserService } from '../user/user.service.js';

export class AuthService {
    constructor(private readonly userService: UserService) {}

    registerUser() {
        return this.userService.createUser();
    }
}
```