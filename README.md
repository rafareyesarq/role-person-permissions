# role-person-permissions

> Primero el valor, después el diagrama.

Un modelo de personas, roles y permisos en Java. Es material de estudio y forma parte de la [Ruta de programador a arquitecto](https://github.com/rafareyesarq/ruta-de-programador-a-arquitecto).

## El problema

En una plataforma no todos pueden hacer lo mismo: un cliente consulta, un vendedor vende, un revisor aprueba y un administrador configura. Además, un permiso puede valer solo por un tiempo. Si eso se resuelve con `if` regados por el código, cambiar quién puede hacer qué se vuelve peligroso.

## Cómo funciona

| Paquete | Qué hace |
| --- | --- |
| `person` | Tipos de persona: interna, externa, joven, adulto mayor. |
| `role` | `Role` y los roles concretos: `Customer`, `Consult`, `Salesman`, `Reviewer`, `SimpleUser`, `AdminProyect`, `AdminPlatform`. |
| `permission` | `MetaPermission` describe un permiso (nombre, objetivo, fecha de inicio y fin, activo); `PermissionCommand` lo une a un rol y a una acción. |
| `command`, `Input`, `Output` | Contratos de apoyo para ejecutar acciones. |

## Uso

Requiere Java 8 o superior.

```bash
javac -d out $(find src -name "*.java")
java -cp out com.co.ao.permission.Demo
```

> **Estado:** hoy no compila. Cuatro archivos tienen una clase pública con otro nombre (por ejemplo, `GestionVariables.java` declara `Init`). Se corrige renombrando los archivos o las clases.

## Decisiones y trade-offs

- **Permisos con vigencia:** cada permiso tiene inicio y fin, útil para accesos temporales. El costo es manejar fechas y zonas horarias con cuidado.
- **Persona, rol y permiso separados:** una persona puede cambiar de rol sin tocar los permisos, y un permiso puede darse a varios roles.

## Licencia

Pendiente de definir.

---

Hecho por [Rafael Reyes](https://github.com/rafareyesarq), arquitecto empresarial.
