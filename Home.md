Flyaround API is an open API for pilots who want to share their experiences of beautiful flights.


## Installing JWT Authentication
Generate the ssh keys:
    $ openssl genrsa -out app/var/jwt/private.pem -aes256 4096
    $ openssl rsa -pubout -in app/var/jwt/private.pem -out app/var/jwt/public.pem