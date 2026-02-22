# Actions

Actions are triggered on button press via the `on_press` field.

## HTTP

```toml
on_press = { action = "http", method = "POST", url = "https://example.com/webhook" }
```

With headers and body:

```toml
on_press = { action = "http", method = "POST", url = "http://ha.local:8123/api/services/light/toggle", headers = { "Authorization" = "Bearer ${HA_TOKEN}" }, body = '{"entity_id": "light.living_room"}' }
```

Methods: GET, POST, PUT, DELETE, PATCH.

## Shell

```toml
on_press = { action = "shell", command = "sudo reboot" }
```

Runs via `/bin/sh -c`. Output logged at debug level.

## Navigate

```toml
on_press = { action = "navigate", page = "lights" }
```

## Back

```toml
on_press = { action = "back" }
```

## Home

```toml
on_press = { action = "home" }
```
