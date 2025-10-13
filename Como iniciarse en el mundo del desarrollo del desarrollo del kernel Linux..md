## 

## Como iniciarse en el mundo del kernel Linux (Sin aun meterse en desarrollo).

Muchos se han preguntado como empezar a colaborar con Linux (Esto es distinto a GNU/Linux acá trataremos únicamente del kernel) y se ahn encontrado con poca o nula información al respecto, pues bien lo primero a tener en cuenta es que se debe tener conocimiento medio-avanzado de C (Ojo, no confundir con C++) y en los últimos años, conocimiento en Rust.

¿Quieres Aprender C? eso lo trato en este Artículo (Por que aprender C en la actualidad: spoiler, es la columna vertebral de gran parte del mundo, incluido Linux)

Vamos con un poco de contexto rápido. C++ a muy grandes rasgos sería "C con clases" (Viene del paradigma de programación orientado a objetos) Y C es un lenguaje creado en los 70s (Si, ya tiene más de 50 años) cuyo modo de programación es más estructurado, aunque hay una proto especies de clases como lo son las struct, pero se queda aún lejos de las clases que implentó C++.

Como dato adicional, Linus Torvalds **ODIA** C++ por diversas razones explicadas en el [siguiente artículo](https://www.silicon.es/linus_odia_c-99218) entonces no, ni por sospecha hay que aprender C++ si se quiere entrar en el mundo del kernel, y eso a nivel de desarrollo, a nivel de sysadmin no es necesario programar pero si conocer como funciona.


**¿Qué es aprender Linux?**

Aprender Linux no es usar Arch, Gentoo o similares, o usar un tiling manager como i3 o Hyprland. Aprender Linux es (Y esto lo saco simplemente del libro de how linux works ya que es "lo básico" al saber Linux)

* Tipos de filesystems y sus diferencias (Para saber por que usar uno u otro dependiendo del contexto)

* Como es el proceso de booteo

* Init service, administración y configuración

* Archivos escenciales del sistema y su razón de ser

* Configuración y administración de módulos del kernel

* Configuración y servicios de red

* Configuración y manipulación de periféricos

* Mantenimiento y configuración del kernel para propósitos puntuales

* Cifrado (Como Luks)

* LVM2 (Manejo de volumenes (Entíendase como discos por así decirlo para que se entienda))

* Montajes y persistencias de unidades (Como fstab)

* Qué es el instramfs

* Cronjobs

* Logging

Y eso muy por encima, me estoy saltando cosas como Hardening, redes a profundidad, virtualización, empaquetado y gestión de software, backups, gestión de usuarios, run levels, etc.

¿Cómo saber si de verdad sabes linux? 
Fácil, puedes hacer labs personales en local como:

* Levantar un host con dos VLAN y un bond activo

* Crear un LV Cifrado y montarlo

* Forzar un Out Of Memory y después hacer un rastreo de donde sucedió y por qué (Acá aplicas el tema de logging)

* reducir el tiempo de boot usando opciones del init como systemd-analyze o systemd-blame (Ven por que es tan bonito Systemd)

¿Dónde aprender? 

Dos libros para empezar y dos cursos, de una vez advierto, el Inglés en cualquier cosa de tecnología no es opcional, no sabes inglés, te jodiste, o te esfuerzas o te resignas, no hay espacio para negociaciones, aunque existen recursos en español, el mundo de linux, ese donde trabajas para mega emrpesas, donde te certificas, donde viajas por el mundo y ganas miles de dólares, existe única y exclusivamente en Inglés.

[The Linux Command Line]([Linux Command Line Books by William Shotts](https://www.linuxcommand.org/tlcl.php))

[How Linux Works](https://ia904605.us.archive.org/10/items/LinuxLibgen/203.How%20Linux%20Works%3A%20What%20Every%20Superuser%20Should%20Know.pdf)

[Curso basico de Linux y terminal en español](https://www.youtube.com/watch?v=qWrgoCP6q3M&list=PLN9u6FzF6DLTRhmLLT-ILqEtDQvVf-ChM)

[Introduction to Linux (LFS101) - Linux Foundation - Education](https://training.linuxfoundation.org/training/introduction-to-linux/) 

Lo ideal es a futuro si quieres vivir de Linux hacer las siguientes certificaciones que son el nivel básico de entrada (Cualquiera de las dos)

[Linux Foundation Certified System Administrator (LFCS) - Linux Foundation - Education](https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/)

[LPI Certifications](https://oscert.eu/en/lpi-certifications/lpic-1)
