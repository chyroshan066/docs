For validation using validation pipe, we first need to install **class-validator** and  **class-transformer**; 

```
pnpm i class-validator class-transformer
```

Then we need to bind the **ValidationPipe** at the application level i.e; in **main.ts**;

```
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe());
  await app.listen(process.env.PORT ?? 3000);
}
```

After that, we can add validation rules in the **DTO** itself;

```
import { IsEmail, IsString } from 'class-validator';

export class RegisterDto {
    @IsString()
    fname: string;

    @IsString()
    lname: string;

    @IsEmail()
    email: string;

    @IsString()
    password: string;
}  
```