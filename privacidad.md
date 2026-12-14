# Política de Privacidad — Finanzas

**Última actualización:** 14 de diciembre de 2026

## 1. Responsable del tratamiento

**Antoni Soriano**
Vinaròs (Castellón), España
Correo de contacto: `tonet1987@gmail.com`

Esta aplicación es un proyecto personal sin ánimo de lucro. No existe una
empresa detrás ni se presta un servicio comercial a terceros.

## 2. Qué es esta aplicación

**Finanzas** es una aplicación de gestión de finanzas domésticas, de uso
privado, alojada en un servidor doméstico propiedad del responsable y
situado en su domicilio, en España. No está abierta al público: solo
acceden el titular y las personas que él invita expresamente mediante un
enlace de un solo uso.

## 3. Qué datos se tratan

- **Datos de cuentas bancarias**: identificador de la cuenta, saldo y
  movimientos (fecha, importe, concepto y comercio).
- **Datos de autenticación**: nombre de usuario y contraseña cifrada
  mediante scrypt.
- **Datos de retribución**: cuando el usuario los sube voluntariamente,
  nóminas en PDF y datos de incentivos laborales.
- **Datos introducidos manualmente**: categorías, presupuestos, notas y
  anotaciones sobre los movimientos.

No se recogen datos de navegación, no se utilizan cookies de seguimiento
ni herramientas de analítica, y no se elabora ningún perfil comercial.

## 4. Con qué finalidad

Los datos se tratan únicamente para mostrar al propio usuario su
situación financiera: saldos, categorización del gasto, presupuestos,
detección de suscripciones recurrentes y seguimiento de su retribución.
No se emplean para ninguna otra finalidad.

## 5. Base jurídica

El consentimiento explícito del interesado, que es a la vez el usuario de
la aplicación. El acceso a las cuentas bancarias se autoriza por el
propio titular ante su entidad bancaria y puede revocarse en cualquier
momento, tanto desde la aplicación como desde la banca electrónica de la
entidad.

## 6. Acceso a las cuentas bancarias

El acceso se realiza a través de **Enable Banking**, proveedor de
servicios de información sobre cuentas conforme a la directiva PSD2.

- El acceso es **exclusivamente de lectura**. La aplicación no puede
  ordenar transferencias, pagos ni ninguna otra operación.
- En ningún momento la aplicación conoce ni almacena las credenciales de
  banca electrónica del usuario: la autenticación se realiza directamente
  en el entorno de la entidad bancaria.
- La autorización caduca a los 180 días y debe renovarse de forma
  expresa.

## 7. Dónde se almacenan los datos

En una base de datos PostgreSQL alojada en el servidor doméstico del
responsable, en España. **Los datos no salen de ese servidor**: no se
alojan en servicios en la nube, no se transfieren fuera del Espacio
Económico Europeo y no se ceden ni venden a terceros.

El acceso remoto a la aplicación se realiza mediante una red privada
cifrada, sin exponer el servicio a internet.

## 8. Conservación

Los datos se conservan mientras el usuario mantenga su cuenta activa.
Cada usuario puede eliminar su cuenta desde el apartado de Ajustes, lo
que borra todos sus datos de forma permanente.

## 9. Destinatarios

Ninguno. Los datos no se comunican a terceros, con la única excepción del
propio proveedor de acceso bancario (Enable Banking) en la medida
imprescindible para obtener la información de las cuentas autorizadas.

## 10. Derechos del interesado

Cualquier usuario puede ejercer sus derechos de acceso, rectificación,
supresión, limitación, portabilidad y oposición escribiendo a la
dirección de contacto indicada en el apartado 1. La mayoría de ellos
puede ejercerlos directamente desde la propia aplicación: consultar y
modificar sus datos, exportar sus movimientos a CSV y eliminar su cuenta.

Asimismo, puede presentar una reclamación ante la Agencia Española de
Protección de Datos (www.aepd.es).

## 11. Seguridad

Las contraseñas se almacenan cifradas mediante scrypt. La aplicación
incorpora protección frente a falsificación de peticiones (CSRF) y
bloqueo por intentos fallidos de acceso, tanto por usuario como por
dirección IP. Cada usuario accede únicamente a sus propios datos.

## 12. Cambios

Cualquier modificación de esta política se reflejará en este mismo
documento, actualizando la fecha que figura al inicio.
