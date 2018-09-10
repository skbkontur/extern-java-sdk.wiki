# ExternEngine 

`ExternEngin` предоставляет основные сервисы для работы с `ExternApi`

Для его создания и конфигурации используется `ExternEngineBuilder`

```java
ExternEngine engine = ExternEngineBuilder.createExternEngine()
    .apiKey(apiKey)
    .<authType>
    .сryptoProvider(new CryptoProviderMSCapi())
    .accountId(acountId)
    .userIpProvider(() -> "80.247.184.194")
    .build();
```

На месте `<authType>` указывается ваш тип аутентификации со всеми необходимыми данными (см. `EngineBuilder.AuthProviderSyntax`)

Есть ещё варианты с Configuration в перегрузке: 
1) `authFromConfiguration` сам попробует аутентифицироваться по логину и паролю, а если их нет — по доверительной аутентификации. Кидает ошибки, если не найдёт нужных данных в `Configuration`.
2) `createExternEngine(Configuration)` достанет информацию об аккаунте и apiKey из Configuration, но тип аутентификации нужно будет задать руками, а все остальные параметры — переопределить.