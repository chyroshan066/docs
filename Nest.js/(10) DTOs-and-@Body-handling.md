A **DTO (Data Transfer Object)** carries data from the **client request → controller → service.**
<br> A DTO is just a class (or interface) you define yourself:

```
export class RegisterUserDto {
    fname: string;
    lname: string;
    email: string;
    password: string;
}    
```

It's better if we define **DTO** class or interface by creating a separate file **(Eg: .dto.ts)** inside **dto** folder within the **module** directory:

![dto-file-folder-directory](../images/dto-file-folder-directory.png)

```
register(@Body() registerUserDto: RegisterDto) {
    const result = this.authService.registerUser(registerUserDto);
    return result;
}
```

**@Body()** is a parameter decorator that tells Nest to take the request body and give it to that parameter.