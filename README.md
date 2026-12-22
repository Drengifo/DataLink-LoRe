# DataLink LoRe

Datalogger para ensayos de laboratorio con **3 celdas de carga y 1 LVDT**, y su aplicación para Windows. Desarrollado por [LoRe Ingeniería](https://www.lore-ingenieria.cl).

## Descargar la aplicación

**[Descargar la última versión para Windows](https://github.com/Drengifo/DataLink-LoRe/releases/latest)**: en la sección *Assets*, elige el archivo que termina en `Windows.zip`.

Requiere Windows 10 u 11 de 64 bits. No hay que instalar nada más.

## Empezar

1. Descomprime el zip y abre `DataLink LoRe.exe`. Tarda unos segundos en aparecer.
2. Si Windows muestra "Windows protegió su PC", es porque el programa no tiene firma digital. Elige **Más información** y luego **Ejecutar de todas formas**.
3. Conecta el equipo por USB. La aplicación encuentra el puerto sola y muestra **CONECTADO** abajo a la izquierda.
4. En **Configuración**, ingresa el factor de calibración de cada sensor y guarda.
5. En **Ensayo en vivo**, usa **CERO / TARA**, escribe el nombre del ensayo e inícialo.

> **Calibra antes de medir.** Con el factor inicial (`1.0`) la pantalla muestra cuentas del conversor, no kgf ni mm. La calibración se guarda en cada computador, no en el equipo.

## Ensayos

Los ensayos quedan en `Documentos\LoReING\Datalogger\Ensayos`: un `.csv` con los datos y un `.json` con la configuración usada. Desde **Ensayos guardados** se pueden revisar y exportar a Excel.

## Si no conecta

- Prueba con otro cable USB: algunos solo cargan y no transmiten datos.
- Cierra cualquier otro programa que esté usando el puerto COM.

## Licencia

© 2026 LoRe Ingeniería Ltda. Todos los derechos reservados. El uso de la aplicación no transfiere propiedad intelectual. No se autoriza su copia, redistribución ni modificación sin permiso escrito.
