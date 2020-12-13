# How to use

### docker-compose up
this will start DB, mercure and emqx

### bin/console messenger:consume -v
this will have Symfony watch for commands (ROADMAP, need to copy this from my private branch)

### bin/console mqttLoop
this will start the never ending subscriber to the MQTT

### install jwt tokens
[instructions from api-platform.com](https://api-platform.com/docs/core/jwt/#jwt-authentication)

```mkdir config/jwt
jwt_passphrase=${JWT_PASSPHRASE:-$(grep ''^JWT_PASSPHRASE='' .env | cut -f 2 -d ''='')}
echo "$jwt_passphrase" | openssl genpkey -out config/jwt/private.pem -pass stdin -aes256 -algorithm rsa -pkeyopt rsa_keygen_bits:4096
echo "$jwt_passphrase" | openssl pkey -in config/jwt/private.pem -passin stdin -out config/jwt/public.pem -pubout 
```
