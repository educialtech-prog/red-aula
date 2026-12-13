# RED Aula 4 — simulador docente no oficial

Aplicación estática, en español, basada en las dos capturas aportadas y el Manual RED Directo Afiliación (octubre 2019, páginas 6–19). No solicita credenciales ni se conecta a organismos públicos. Solo utilizar datos ficticios.

## Publicación
1. Crear un repositorio público en GitHub llamado `red-aula`.
2. Subir `index.html` y este README a la raíz del repositorio.
3. En Settings > Pages, elegir Deploy from a branch, main, / (root), Save.
4. Abrir la URL que muestra GitHub Pages.

## Prácticas
Entrar en Afiliación Online Prácticas. Abrir la ficha de prácticas bajo el menú.
- CCC 99 / 000000001, régimen 0111.
- Lucía Ejemplo Ruiz: NAF 990000000001, IPF AULA00001; inicialmente sin alta.
- Marcos Ejemplo Sol: NAF 990000000002, IPF AULA00002; inicialmente en alta.
- Alta de Lucía: situación 01, contrato 100, grupo 07, fecha actual.
- Cambio de contrato: 200, coeficiente 750.
- Consultar trabajadores de la empresa; solicitar IDC o vida laboral.
- Baja voluntaria: situación 51, fecha actual.
- Movimiento previo: fecha futura hasta 60 días; modificar o eliminar desde el menú.
- Alta de empresas: usar un identificador de ejemplo y completar los datos ficticios.

Los datos se guardan en localStorage del navegador. Reiniciar y exportar desde la ficha de prácticas. Los informes se imprimen mediante el navegador y carecen de validez legal.

## Límites
Menús completos según capturas; las opciones sin implementación muestran un aviso. Formularios y validaciones simplificados, no equivalentes al sistema real. Los movimientos previos no se consolidan automáticamente. La asignación de CCC es un ejercicio independiente y no habilita afiliaciones en el nuevo CCC. No reproduce certificados ni huellas electrónicas oficiales. Sintaxis JavaScript comprobada con Node; el entorno bloqueó la navegación de Chromium, por lo que no se completó la prueba integral.
