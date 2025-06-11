## Embeds
### Basic embed usage
Basic usage of the library in your projects code. The library provides you an option to build
an embed using the `EmbedBuilder` class and choose when to send it using the `inject` method call.

> :information_source: **Note:** this is just a basic embed example, more builder options are available.

```java
package com.example.test;

import dev.ceymikey.injection.EmbedBuilder;
import dev.ceymikey.injection.DiscordPayload;

public class TestClass {
    public void testMethod() {
        /* Use the EmbedBuilder class to build a new embed */
        /* with the correct properties */
        EmbedBuilder builder = new EmbedBuilder.Construct()
                .setUrl("WEBHOOK_URL")
                .setTitle("This is a test embed title!")
                .setDescription("This is a test embed description!")
                .setColor(12370112) // Gray color (RGB)
                .setFooter("Small text at the bottom of the embed")
                .build();
        /* This sends the actual embed */
        /* This gives you the freedom to build the embed early */
        /* and send it later on in your code whenever you want */
        DiscordPayload.inject(builder);
    }
}
```

### Embed safety
Soon

## Text (basic content)
### Basic text usage
Want to send a basic message? Not a problem! Simply call MessageBuilder#sendPlain
```java
MessageBuilder.sendPlain("EMBED_URL", "Cool message");
```