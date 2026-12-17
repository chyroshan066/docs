We can access environment variables by calling **process.env.[variable_name]**. 
<br> But before that we need to configure it. First step is installing **@nestjs/config** using the following command:

```
pnpm i @nestjs/config
```

After that we need to add **ConfigModule** to the **imports** array of root **app module**. This could be done as;

```
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [ConfigModule.forRoot()],
  controllers: [AppController],
  providers: [AppService],
})
```