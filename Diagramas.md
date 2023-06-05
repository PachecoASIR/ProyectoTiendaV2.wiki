# DIAGRAMAS

## PROBLEMATICA

En esta página de la Wiki subimos el código fuente de lo que sería la v1 de nuestros diagramas a falta de modificaciones. Estas modificaciones por ahora no se pueden llevar a cabo debido a un error que se produce a la hora de renderizar nuestros diagramas por mermaid y al desconocer su aspecto decidimos no realizar más modificaciones hasta encontrar una solución.

![Mermaid](https://github.com/PachecoASIR/ProyectoTiendaV2/assets/92458106/51e888a6-2ad3-49c4-bcb1-4f589222f526)

## CÓDIGO

### DIAGRAMA DE CLASES

Esta sería la V1 del diagrama de clases, puede presentar errores pero no se pudo comprar su funcionamiento.

    class controlador {
        <<Controlador>>
        - met: metodos
        - x: usuario
        - log: Login
        - reg: Registro
        - cata: CatalogoEstilo
        - cata2: CatalogoEstilo2
        - cns: CatalogoNoSesion
        - cns2: CatalogoNoSesion2
        - Per: Perfil
        - Amazon: Amazon
        - Anillo: Anillo
        - Casio: Casio
        - Caña: Caña
        - Chanel: Chanel
        - Iphone: Iphone
        - Nokia: Nokia
        - PS5: PS5
        - Pendientes: Pendientes
        - Rolex: Rolex
        - Volante: Volante
        - XBOX: XBOX
        - direc: Direccion
        - paypal: Paypal
        - tarjeta: Tarjeta
        - completado: Completado

        + controlador(log: Login, reg: Registro, user: usuario, cns: CatalogoNoSesion, cns2: CatalogoNoSesion2, cata: CatalogoEstilo, cata2: CatalogoEstilo2, Per: Perfil, Amazon: Amazon, Anillo: Anillo, Casio: Casio, Caña: Caña, Chanel: Chanel, Iphone: Iphone, Nokia: Nokia, PS5: PS5, Pendientes: Pendientes, Rolex: Rolex, Volante: Volante, XBOX: XBOX, direc: Direccion, paypal: Paypal, tarjeta: Tarjeta, completado: Completado)
        + Registrar(): void
        + irRegistro(): void
        + irPerfil(): void
        + irLogin(): void
        + LoginCns(): void
        + LoginCns2(): void
        + PS1(): void
        + PS2(): void
        + volverCa(): void
        + ircata2(): void
        + irperfil2(): void
        + volverCata1(): void
        + irIphone(): void
        + irCaña(): void
        + irXBOX(): void
        + irPS5(): void
        + irPendientes(): void
        + irRolex(): void
        + irNokia(): void
        + irChanel(): void
        + irAnillo(): void
        + irCasio(): void
        + irVolante(): void
        + irAmazon(): void
        + volverAmazon(): void
        + volverAnillo(): void
        + volverCasio(): void
        + volverCaña(): void
        + volverChanel(): void
        + volverIphone(): void
        + volverNokia(): void
        + volverPS5(): void
        + volverPendientes(): void
        + volverRolex(): void
        + volverVolante(): void
        + volverXBOX(): void
        + comprarAmazon(): void
        + comprarAnillo(): void
        + comprarCasio(): void
        + comprarCaña(): void
        + comprarChanel(): void
        + comprarIphone(): void
        + comprarNokia(): void
        + comprarPS5(): void
        + comprarPendientes(): void
        + comprarRolex(): void
        + comprarVolante(): void
        + comprarXBOX(): void
        + pagoDirec(): void
        + pagoPaypal(): void
        + pagoTarjeta(): void
        + volverDirec(): void
        + volverPaypal(): void
        + volverTarjeta(): void
        + irCompletado(): void
        + volverCompletado(): void
    }

    class Login {
        - email: String
        - password: String

        + Login()
        + getEmail(): String
        + getPassword(): String
        + setEmail(email: String): void
        + setPassword(password: String): void
    }

    class Registro {
        - email: String
        - password: String
        - nombre: String
        - apellido: String
        - direccion: String

        + Registro()
        + getEmail(): String
        + getPassword(): String
        + getNombre(): String
        + getApellido(): String
        + getDireccion(): String
        + setEmail(email: String): void
        + setPassword(password: String): void
        + setNombre(nombre: String): void
        + setApellido(apellido: String): void
        + setDireccion(direccion: String): void
    }

    class CatalogoNoSesion {
        + CatalogoNoSesion()
        + mostrarCatalogo(): void
    }

    class CatalogoNoSesion2 {
        + CatalogoNoSesion2()
        + mostrarCatalogo(): void
    }

    class CatalogoEstilo {
        + CatalogoEstilo()
        + mostrarCatalogo(): void
    }

    class CatalogoEstilo2 {
        + CatalogoEstilo2()
        + mostrarCatalogo(): void
    }

    class Perfil {
        - email: String
        - password: String
        - nombre: String
        - apellido: String
        - direccion: String

        + Perfil()
        + getEmail(): String
        + getPassword(): String
        + getNombre(): String
        + getApellido(): String
        + getDireccion(): String
        + setEmail(email: String): void
        + setPassword(password: String): void
        + setNombre(nombre: String): void
        + setApellido(apellido: String): void
        + setDireccion(direccion: String): void
    }

    class Amazon {
        + Amazon()
        + comprar(): void
    }

    class Anillo {
        + Anillo()
        + comprar(): void
    }

    class Casio {
        + Casio()
        + comprar(): void
    }

    class Caña {
        + Caña()
        + comprar(): void
    }

    class Chanel {
        + Chanel()
        + comprar(): void
    }

    class Iphone {
        + Iphone()
        + comprar(): void
    }

    class Nokia {
        + Nokia()
        + comprar(): void
    }

    class PS5 {
        + PS5()
        + comprar(): void
    }

    class Pendientes {
        + Pendientes()
        + comprar(): void
    }

    class Rolex {
        + Rolex()
        + comprar(): void
    }

    class Volante {
        + Volante()
        + comprar(): void
    }

    class XBOX {
        + XBOX()
        + comprar(): void
    }

    class Direccion {
        + Direccion()
        + pagar(): void
    }

    class Paypal {
        + Paypal()
        + pagar(): void
    }

    class Tarjeta {
        + Tarjeta()
        + pagar(): void
    }

    class Completado {
        + Completado()
        + mostrarCompletado(): void
    }

    class usuario {
        - email: String
        - password: String
        - nombre: String
        - apellido: String
        - direccion: String

        + usuario()
        + getEmail(): String
        + getPassword(): String
        + getNombre(): String
        + getApellido(): String
        + getDireccion(): String
        + setEmail(email: String): void
        + setPassword(password: String): void
        + setNombre(nombre: String): void
        + setApellido(apellido: String): void
        + setDireccion(direccion: String): void
    }

    controlador --> usuario
    controlador --> Login
    controlador --> Registro
    controlador --> CatalogoNoSesion
    controlador --> CatalogoNoSesion2
    controlador --> CatalogoEstilo
    controlador --> CatalogoEstilo2
    controlador --> Perfil
    controlador --> Amazon
    controlador --> Anillo
    controlador --> Casio
    controlador --> Caña
    controlador --> Chanel
    controlador --> Iphone
    controlador --> Nokia
    controlador --> PS5
    controlador --> Pendientes
    controlador --> Rolex
    controlador --> Volante
    controlador --> XBOX
    controlador --> Direccion
    controlador --> Paypal
    controlador --> Tarjeta
    controlador --> Completado

### DIAGRAMA DE SECUENCIA

    participant CatalogoNoSesion
    participant Usuario
    participant Login
    participant CatalogoEstilo

    Usuario->>CatalogoNoSesion: Iniciar sesión
    CatalogoNoSesion-->>Login: Permiso Concedido
    Login->>CatalogoEstilo: Realizar solicitud

    alt Solicitud fallida
        Login-->>Usuario: Procesando solicitud
        Usuario-->>Login: Confirmar acción
        Login-->>Usuario: Acción fallida (Cuenta Inexistente)
        Usuario->>Login: Registrar usuario
        Login-->>Usuario: Solicitud completada
    end
    Login->>CatalogoEstilo: Permiso concedido