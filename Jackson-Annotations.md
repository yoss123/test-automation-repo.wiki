### Java
```Java
package com.example.modal;

import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.annotation.JsonView

public class PcnComment {

    @JsonProperty("id")
    @JsonView({JsonViews.Response.class,JsonViews.Create.class,JsonViews.Update.class})
    Integer id;
}
```