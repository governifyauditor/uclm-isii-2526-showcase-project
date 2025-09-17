
# Auditar proyectos de ISII-2526 con Bluejay.

## 1. Crear y configurar el repositorio.

**1.1. Crear un repositorio en GitHub usando la actividad de GitHub Classroom correspondiente.**

- Actividad disponible en ...
- Selecciona tu UVUS.
- Selecciona tu grupo `GX-XY` o créalo si aún no existe.
- Acepta el assignment para poder acceder al repositorio de GitHub.

**1.2. En la rama main modificar el archivo `info.yml`.**

info.yml:
```yaml
project:
  name: 'ISII-2526-GX-XY'
  owner: 'LX'
  teamId: 'XY'
  identities: {}
  notifications:
    email: 'member1@gmail.com,member2@gmail.com,member3@gmail.com,member4@gmail.com'
  members:
    member1:
      name: 'Javier'
      surname: 'Fernández' 
      githubUsername: 'JaviFdez7'
    member2:
      name: 'Member'
      surname: 'User'
      githubUsername: 'member2'
    member3:
      name: 'Member'
      surname: 'User'
      githubUsername: 'member3'
    member4:
      name: 'Member'
      surname: 'User'
      githubUsername: 'member4'
```

- Rellenar las X,Y.
    > Por ejemplo, el grupo 54 del Laboratorio 5:
    >```yaml
    >name: 'PSG2-2425-G5-54'
    >owner: 'L5'
    >teamId: '54'
    >```

- Sustituir los datos de cada memberN por los del miembro real.
- Si el número de miembros es menor de los que hay en la plantilla, eliminar los últimos que sobren (por ejemplo, si son 5 miembros, eliminar el bloque completo de `member6`)
- Modificar la cadena de `notifications.email` para que contengan sólo los correos de todos los miembros separados por comas y sin espacios.

## 3. Unir el proyecto a la asignatura auditada por Bluejay

- Accede a [join.bluejay.governify.io](https://join.bluejay.governify.io).
- Añade la **URL del repositorio** de GitHub.
- Click en **CHECK**. Si ha dado error revisa la [sintaxis](https://www.yamllint.com/) del info.yml.
- **Selecciona la clase** a la que te quieres unir (ISII-2526) y especifica el código que te dará tu profesor.
- Click en **JOIN**.
- En caso de que haya algún otro problema al configurar Bluejay, el equipo de soporte está disponible en [un canal de Gitter dedicado](https://app.gitter.im/#/room/!VTAnLfNgxrEdydQgWd:gitter.im).


