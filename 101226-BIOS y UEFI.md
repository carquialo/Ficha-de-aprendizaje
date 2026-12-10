### 10 de diciembre de 2026 — BIOS y UEFI

- Lo que sé hacer ahora : Explicar desde que se pulsa el botón de encendido, distinguiendo que la BIOS/UEFI reside en la placa base (no en la CPU), y entender entre depender un sector clásico de MBR frente a usar archivos de partición con UEFI para arrancar más rápido y seguro. 

- Qué me costó más : Distinguir qué hace exactamente el MBR frente a la partición UEFI; pero lo aclaré viendo el MBR como un bloque diminuto inicial y la partición UEFI es una partición con sistemas de archivos que guarda ficheros de arranque (como .efi) permitiendo que el firmware elija entre distintos sistemas o gestores.

- Dónde o para qué lo usaría en un caso real: En caso de DUal boot (teniendo dos sistemas operativos como linux y windows) o en soporte técnico para diagnosticar por qué sistema deja arrancar o qué orden de arranque está aplicando la UEFI/BIOS. 