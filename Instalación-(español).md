<!-- made from README.md's install steps, sha1 98568beb44b7 -->
> [!NOTE]
> Esta página resume en español las instrucciones de instalación del README en inglés. La tradujo una IA y no la ha revisado un
> hablante nativo. Para los detalles, consulte el [README en inglés](https://github.com/alexkozler/Gen5W-EQ-Engine#install); si hay
> diferencias, vale lo que dice el README en inglés.

## Antes de empezar

- EQ Engine solo funciona en las unidades principales Gen5W **con Android**, es decir, en las que se puede instalar NEMESIS.
  No se puede usar en unidades con Linux (ccOS).
- La unidad principal debe tener **NEMESIS** instalado (vea su [README](https://github.com/xwtk/hmg_nemesis#readme)). EQ Engine no
  necesita nada más.
- Descargue `eqengine-stick-<versión>.zip` y `eqengine-rescue-stick-<versión>.zip` (la misma versión) de
  [Releases](https://github.com/alexkozler/Gen5W-EQ-Engine/releases/latest). El archivo `eqengine-<versión>.zip` es para la NEMESIS
  Package Store: copiado por sí solo en una memoria USB, no hace nada.
- Dos memorias USB vacías, formateadas en exFAT o FAT32.
- Hágalo con el vehículo **estacionado**, nunca en reversa: al reiniciar la unidad principal también se reinicia el servicio de la
  cámara de reversa.

## Instalación

1. **Primero, la memoria de rescate.** Descomprima `eqengine-rescue-stick-<versión>.zip` en la raíz de una memoria USB y guárdela en
   la guantera, sin conectar. Sirve para desactivar EQ Engine incluso cuando Android no arranca.
2. **Prepare la memoria de instalación.** Descomprima `eqengine-stick-<versión>.zip` en la raíz de la otra memoria. `NEMESIS.data`
   debe quedar en la raíz de la memoria, no dentro de una carpeta.
3. Con el vehículo encendido y Android en marcha, conecte la memoria de instalación al puerto USB de la unidad principal.
4. Confirme la instalación cuando NEMESIS lo pregunte y deje la memoria conectada hasta que termine. NEMESIS 1.16 muestra
   "Operation completed successfully"; desde NEMESIS 1.17 se abre Package Manager y muestra EQ Engine en Installed.
5. Retire la memoria y **reinicie la unidad principal**. Desde NEMESIS 1.17, NEMESIS Manager ofrece el reinicio cuando termina la
   instalación: "Restart Now" para reiniciar ahora, o "Later" para hacerlo usted más tarde. Si no responde, la unidad se reinicia
   sola al terminar la cuenta regresiva (15 s), así que mantenga el vehículo estacionado. Con NEMESIS 1.16, o después de "Later", apague el vehículo y
   vuelva a encenderlo. Si la memoria sigue conectada después del reinicio, NEMESIS pregunta "Updating EQ Engine
   requires reinstalling": esta vez responda No.
6. Abra EQ Engine desde NEMESIS Manager > My Packages > EQ Engine > Launch. Ponga música: en la página **Estado**, el recuadro
   **Salida** debe mostrar "48 kHz, sin conversión" con Android Auto, o "CarPlay, 44.1 kHz" (o 48 kHz) con CarPlay. El idioma de la
   app se cambia en **Ajustes > Idioma**.

## Actualizar

Instale la versión nueva de la misma forma. Cuando NEMESIS pregunte "Updating EQ Engine requires reinstalling", responda Yes,
espere a que termine y **reinicie la unidad principal** como en el paso 5. Se conservan los ajustes, Perfil 1 a 4 y el idioma.

## Desactivar y desinstalar

- **Desactivar:** desactive **Ajustes > EQ Engine**. El sonido es completamente de fábrica desde el próximo arranque. Solo para CarPlay:
  **Ajustes > EQ en CarPlay**.
- **Desinstalar:** NEMESIS Manager > My Packages > EQ Engine > Uninstall, y luego reinicie la unidad principal. Se borran los ajustes
  y Perfil 1 a 4. Antes puede guardar Perfil 1 a 4 en una memoria USB con **Curvas en USB > Guardar curvas**, en la página del
  ecualizador.
- **Si no puede abrir la app ni NEMESIS Manager:** conecte la memoria de rescate (con Android en marcha, responda Yes; si Android no
  arranca, basta con conectarla) y reinicie la unidad principal.

Si hay problemas: [Troubleshooting](https://github.com/alexkozler/Gen5W-EQ-Engine/wiki/Troubleshooting) (en inglés).
