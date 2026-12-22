Create a **[module_name].guard.ts** file in the same **module** directory.
<br> The sample code for **guard.ts** is written below:

```
import {
    CanActivate,  
    ExecutionContext,
    Injectable,
    UnauthorizedException,
} from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { Request } from 'express';

@Injectable()
export class AuthGuard implements CanActivate {
    constructor(private readonly jwtService: JwtService) {}

    async canActivate(context: ExecutionContext): Promise<boolean> {
        const request = context.switchToHttp().getRequest();
        const token = this.extractTokenFromHeader(request);

        // throw error if token doesn't exist
        if (!token) {
            throw new UnauthorizedException();
        }

        try {
            const payload = await this.jwtService.verifyAsync(token, {
                secret: process.env.JWT_SECRET,
            });  // checks whether token is valid or not
            request['user'] = payload;
        } catch {
            throw new UnauthorizedException();
        }
        return true;
    }

    private extractTokenFromHeader(request: Request): string | undefined {
        const [type, token] = request.headers.authorization?.split(' ') ?? [];  // splits 'Bearer' and 'token'
        return type === 'Bearer' ? token : undefined;
    }
}
```

- **CanActivate** is an interface that forces to implement the method. NestJS internally calls this method. It either returns **true** or **false**.
- **context** is what Nest passes to **canActivate()**. It describes what is currently running.
- **.switchToHttp()** says treat this as an HTTP context. *(Nest can run HTTP, WebSockets, and microservices, and each one hands the handler different arguments)* It returns an object with HTTP-specific helpers.
- **.getRequest()** returns the request object.
- **UnauthorizedException** throws an **error**.
- Decorators like **@Req()** and **@Body()** work only in controller methods. A guard is a plain class with no route parameters, so the only way to reach the request is through **ExecutionContext**.

Then in the **controller** file, we call the **@UseGuards** decorator just above the route which we want to protect and pass the created **guard** class in the decorator parameter 

```
import { UseGuards } from '@nestjs/common';

export class AuthController {
    constructor(
        private readonly authService: AuthService,
        private readonly userService: UserService
    ) {}

    @UseGuards(AuthGuard)
    @Get('profile')
    async getProfile(@Request() req: AuthenticatedRequest) {
        const userId = req.user.sub;

        const user = await this.userService.getUserById(userId);
       
        return {
            id: user?.id,
            fname: user?.fname,
            lname: user?.lname,
            email: user?.email,
        };
    }
}
```