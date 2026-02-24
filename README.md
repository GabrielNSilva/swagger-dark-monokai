# Swagger Dark Monokai

A dark theme for [Swagger UI](https://swagger.io/tools/swagger-ui/) inspired by the [Monokai](https://monokai.pro/) color scheme.

![Monokai Palette](https://img.shields.io/badge/theme-monokai-272822?style=flat-square&labelColor=272822&color=a6e22e)

## Features

- Full dark background using the Monokai palette (`#272822`)
- Light text (`#f8f8f2`) for maximum readability
- HTTP method badges with distinct Monokai colors:
  - **GET** — cyan `#66d9ef`
  - **POST** — green `#a6e22e`
  - **PUT** — orange `#fd971f`
  - **DELETE** — pink `#f92672`
  - **PATCH** — yellow `#e6db74`
  - **HEAD** — purple `#ae81ff`
- Dark inputs, selects, textareas, and code blocks
- Styled modals, auth dialogs, models section, scrollbars, and more

## Usage

Reference the raw CSS URL directly in your Swagger UI setup:

```
https://raw.githubusercontent.com/GabrielNSilva/swagger-dark-monokai/main/dark-monokai.css
```

### NestJS Example

```typescript
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';

const config = new DocumentBuilder()
  .setTitle('My API')
  .setVersion('1.0')
  .build();

const document = SwaggerModule.createDocument(app, config);

SwaggerModule.setup('api-docs', app, document, {
  customCssUrl:
    'https://raw.githubusercontent.com/GabrielNSilva/swagger-dark-monokai/main/dark-monokai.css',
});
```

### Standalone Swagger UI (HTML)

```html
<link
  rel="stylesheet"
  href="https://raw.githubusercontent.com/GabrielNSilva/swagger-dark-monokai/main/dark-monokai.css"
/>
```

## License

MIT
