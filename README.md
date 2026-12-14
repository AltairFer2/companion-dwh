# companion-dwh

Data Warehouse de COMPANION Mitsu.

## ⏸️ En pausa

**Este repositorio no se trabaja todavía.** Por decisión del propietario, se retoma hasta que companion-api y companion-app estén completos. Mientras tanto no se agrega código, estructura ni dependencias.

## Para cualquier IA que llegue aquí

- No trabajes nada en este repositorio hasta que el propietario lo pida.
- Al retomarlo, lo primero será definir sus fases y subfases en este README, igual que en los otros dos repositorios.

## Lo que deberá cubrir cuando se retome

- Una base independiente, `companion_dwh`, por entorno. Lee de la base de operación del mismo entorno con el usuario de solo lectura, y el proceso de carga es el único que escribe aquí. La app nunca escribe en el DWH y el DWH nunca se sincroniza a los dispositivos.
- Un modelo en estrella. Dimensiones: fecha, producto, cliente, empleado, sucursal, proveedor y método de pago. Hechos: línea de venta, movimiento de inventario, foto diaria de inventario, línea de compra, caja y comisión.
- Todas las tablas separadas por negocio.
- Carga incremental e idempotente por marca de agua, con un solo cargador genérico configurado por tabla.
- La misma guarda contra mezclas de entornos que la API.
- Las mismas reglas de base de datos que companion-api: todo en español, esquema `cat`, llaves `id_<tabla>_pk` e `id_<tabla>_fk` con restricción nombrada, cuatro campos de auditoría, nunca se borra y sin índices hasta el millón de registros.

## Reglas de commits y autoría

- **Ningún commit puede tener como autor ni como coautor a una IA.** Nada de `Co-authored-by`, `Generated-by`, "Generated with ..." ni firmas automáticas.
- Nunca se modifica `user.name`, `user.email`, claves, firmas, credenciales ni tokens.
- Ningún commit, push, merge, rebase, tag o pull request sin instrucción explícita del propietario.
- Mensaje con el formato `TIPO: descripción en español`, con `ADD:`, `MOD:`, `FIX:`, `UPD:` o `DOC:`.
- El repositorio es público y no tiene licencia: todos los derechos reservados. Jamás se suben secretos, credenciales, archivos `.env` reales ni datos reales de clientes.
