First we need to install **@nestjs/jwt** using the following command:

```
pnpm i @nestjs/jwt
```

Then define the **secret key** as an environment variable:

```
JWT_SECRET='SECRET_KEY' // Replace with an actual secret key
```

To access the secret key, we need to add **ConfigModule** to the **imports** array of the **auth.module.ts**. This could be done as;

```
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [ConfigModule.forRoot()],
  controllers: [AuthController],
  providers: [AuthService]
})
```

Install **@nestjs/config**, if not already installed using the command:

```
pnpm i @nestjs/config
```

After that add, **JwtModule** to the **imports** array of **auth.module.ts**;

```
import { JwtModule } from '@nestjs/jwt';

@Module({
  imports: [
    ConfigModule.forRoot(),
    JwtModule.register({
      global: true,
      secret: process.env.JWT_SECRET,
      signOptions: { expiresIn: '60s' },
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService]
})
```

- For extremely secure and sensitive application, keep expiry time as lower as possible. But for less sensitive application, you can keep expiry time a bit higher (like *1h*, *3h* etc.)

Then you can start creating token, by first importing **JwtService** and passing it to the **constructor**

```
import { JwtService } from '@nestjs/jwt';

export class AuthService {
    constructor(
        private readonly userService: UserService,
        private readonly jwtService: JwtService
    ) {}

    async registerUser(registerUserDto: RegisterDto) {
        console.log('registerDto', registerUserDto);

        const saltRounds = 10;
        const hash = await bcrypt.hash(registerUserDto.password, saltRounds);

        const user =  await this.userService.createUser({
            ...registerUserDto, 
            password: hash 
        });

        const payload = { sub: user._id, email: user.email };
        const token = await this.jwtService.signAsync(payload);

        console.log(token);

        return { access_token: token};
    }
}
```

- We can add whatever attribute we want to the **payload**. But since the payload is **encoded**, **not encrypted**, so anyone holding the **token** can read it, hence we mustn't pass any sensitive information in it.
- **signAsync** function of **JwtService** is used to create token, which requires **payload** as an **argument**.