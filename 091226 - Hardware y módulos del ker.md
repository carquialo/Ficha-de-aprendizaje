### 09/12/26 - Hardware y módulos del kernel en Linux.


- Lo qué se hacer ahora: puedo ver los dispositivos conectado por PCI (lspci) o USB (lsusb) y comprobar qué módulos están cargados en memoria con lsmod.
- Distinguí que lsmod no lo carga, sólo los lista.
- Dónde o para qué lo usaría en un caso real: diagnosticar si un dispositivo nuevo como un USB es detectado físicamente por el equipo y si tiene driver cargado. 