# Darwin Notification IDs del simulador de iOS

Inspección local del 14 de diciembre de 2026 en un Mac arm64 con **Xcode 27.2 (27B52)**. Ruta activa de `xcode-select`: `/Applications/Xcode27.2.app/Contents/Developer`.

| Runtime activo | Build y arquitecturas instaladas | `runtimeRoot` | Dispositivo encendido |
| --- | --- | --- | --- |
| iOS 26.1 | `23B86`, arm64 y x86_64 | `/Library/Developer/CoreSimulator/Volumes/iOS_23B86/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS 26.1.simruntime/Contents/Resources/RuntimeRoot` | iPhone 13 (`525543D4-E974-4CC0-89A0-4D147CA60A06`) |
| iOS 27.2 | `24B91014`, arm64 | `/private/var/run/com.apple.security.cryptexd/mnt/com.apple.iPhoneOS.SimulatorRuntime-v24.2.91014.0.DFARet/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS 27.2.simruntime/Contents/Resources/RuntimeRoot` | AndesUI Duo - andes-header (`B7A4C8F9-AF0B-461E-8FA0-BB793B0FBE2D`) |

La ruta convencional `$DEVELOPER_DIR/Applications/Simulator.app` faltaba. Se inspeccionaron `/Applications/Simulator.app/Contents/MacOS/Simulator` (Simulator 26.0, build 1058), `DeviceHub.app` del Xcode activo, `Contents/SharedFrameworks/SimulatorKit.framework`, `/Library/Developer/PrivateFrameworks/CoreSimulator.framework` y los directorios privados adicionales indicados en el apéndice. En iOS 26.1 se analizaron los Mach-O arm64 individuales. En iOS 27.2 se analizaron los Mach-O disponibles y 80 imágenes del cache mediante su `.map`. Su archivo principal y el subcache `.01` ocupaban 1.9 y 1.6 GiB según `ls -lh`. El análisis leyó ambos por mapeo de archivo y dejó el contenido en su ubicación original.

## Publicación desde esta máquina

| Ruta probada con un ID aleatorio propio | iOS 26.1 | iOS 27.2 |
| --- | --- | --- |
| `xcrun simctl spawn <UDID> /usr/bin/notifyutil -p <ID>` | Imprimió `Failed with code 9`. El proceso devolvió 0. | Imprimió `Failed with code 9`. El proceso devolvió 0. |
| `xcrun simctl notify_post <UDID> <ID>` | Devolvió 0 sin error. | Devolvió 0 sin error. |

El `notify.h` del SDK local define el código 9 como `NOTIFY_STATUS_SERVER_NOT_FOUND`. Para repetir una prueba desde este host, usa `xcrun simctl notify_post "$UDID" "$ID"` con el UDID explícito. Había dos dispositivos encendidos. La prueba comprobó el resultado de las herramientas con un ID desechable. La recepción por una app o daemon y los efectos de los IDs del catálogo quedan sin prueba dinámica en esta ejecución.

## Lectura de la evidencia

```text
Nombre literal → notify_post, notify_register_* o centro Darwin de CF → Confirmado
Plist del runtime → com.apple.notifyd.matching → Notification          → Confirmado
Cadena exacta en una imagen pertinente sin llamada resuelta            → Probable
```

- **Confirmado · publicación** identifica una llamada que emite el ID. **Confirmado · registro** identifica un consumidor. **Confirmado · plist** identifica una condición de lanzamiento o activación declarada por un agente o daemon. **Confirmado · host** identifica un nombre del host cuya disponibilidad dentro del simulador queda por demostrar.
- **Probable** conserva una cadena con contexto pertinente. Puede corresponder a una preferencia, un identificador interno o un mecanismo diferente de Darwin.
- Cuando aparecen direcciones, son direcciones virtuales estáticas del Mach-O o del cache. Los orígenes de plist abreviados como `LaunchDaemons/…` y `LaunchAgents/…` se resuelven bajo `$runtimeRoot/System/Library`. El apéndice emite las rutas y las claves completas de cada coincidencia. Los números 26.1 y 27.2 indican dónde se vio evidencia. La etiqueta **distribuido** en el componente iPhone de CoreSimulator indica que el ejecutable de destino iOS está instalado con el host.
- Un evento confirmado puede señalar un cambio ya producido o requerir un estado de libnotify, un proceso activo o permisos de publicación. El repost por sí solo puede dejar ese estado intacto. Los propósitos de las tablas se infieren del nombre y el consumidor salvo cuando se indica una ruta de código concreta.

**Inventario** · 369 nombres únicos, con 348 confirmados por evidencia estática y 21 probables. En los plists se localizaron 527 nombres únicos entre las dos versiones. Las tablas conservan los relacionados con el uso del simulador y sus subsistemas principales. Los resultados completos de las consultas se pueden regenerar con el apéndice.

## UIKit, teclado y gestos

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `AppleKeyboardsPreferencesChangedNotification` | `LaunchDaemons/com.apple.TextInput.kbd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en preferencias del teclado. |
| `AppleKeyboardsSettingsChangedNotification` | `LaunchDaemons/com.apple.triald.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en ajustes del teclado. |
| `com.apple.keyboard.isDictationRunning` | `UIKitCore` iOS 26.1 · `notify_register_check` `0xead1c8`<br>`UIKitCore` iOS 26.1 · `notify_post` `0xec971c`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c44f36f0`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c451097c` | Confirmado · publicación y registro | Comunicar si el dictado está en ejecución. |
| `com.apple.keyboard.isOnScreen` | `UIKitCore` iOS 26.1 · `notify_register_check` `0xf558fc`<br>`UIKitCore` iOS 26.1 · `notify_post` `0xf9d804`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c459f608`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c45ee6a4` | Confirmado · publicación y registro | Comunicar si el teclado está visible. |
| `com.apple.keyboard.proxGestureEnabled` | `UIKitCore` iOS 26.1 · `notify_register_check` `0xf55958`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c459f664` | Confirmado · registro | Actualizar la habilitación de gestos de proximidad del teclado. |
| `com.apple.private.restrict-post.keyboard.DictationInfoIsOnScreen` | `UIKitCore` iOS 26.1 · `notify_register_check` `0xeb8844`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c44fee94` | Confirmado · registro | Consultar o avisar de la visibilidad de la interfaz de dictado. El nombre indica publicación restringida. |
| `com.apple.swiftuitrace.uikit` | `UIKitCore` iOS 27.2 · `notify_register_dispatch` `0x1c54a9614` | Confirmado · registro | Señal del trazado de SwiftUI relativa a `uikit`. |
| `com.apple.TextInput.RemoveAllDynamicDictionariesNotification` | `LaunchDaemons/com.apple.biomed.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Solicitar la eliminación de los diccionarios dinámicos del teclado. |
| `com.apple.UIKit.ForceGraphicsQuality` | `UIKitCore` iOS 26.1 · `notify_register_dispatch` `0xd1daa4`<br>`UIKitCore` iOS 27.2 · `notify_register_dispatch` `0x1c435edd8` | Confirmado · registro | Forzar o refrescar la calidad gráfica que usa UIKit. |
| `com.apple.UIKit.InternalPreferences` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0x15e6178`<br>`UIKitCore` iOS 27.2 · `CF Darwin AddObserver` `0x1c54c46a4` | Confirmado · registro | Refrescar preferencias internas de UIKit. |
| `com.apple.UIKit.LoggingPreferences` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0x15d4e68`<br>`UIKitCore` iOS 27.2 · `CF Darwin AddObserver` `0x1c4c7c76c` | Confirmado · registro | Refrescar preferencias de logging de UIKit. |
| `com.apple.UIKit.ScrollPocketStatistics` | `UIKitCore` iOS 26.1 · `notify_register_check` `0x1ac824`<br>`UIKitCore` iOS 26.1 · `notify_post` `0x1ac840`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c50b5038`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c50b5054` | Confirmado · publicación y registro | Solicitar o controlar estadísticas internas de desplazamiento. |
| `com.apple.UIKit.SimulatorShake` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x100035ed4`<br>`UIKitCore` iOS 26.1 · `notify_register_dispatch` `0x11997fc`<br>`UIKitCore` iOS 27.2 · `notify_register_dispatch` `0x1c48171a4` | Confirmado · publicación y registro | Simular el gesto de sacudir en UIKit. |
| `com.apple.UIKit.SimulatorSlowMotionAnimationState` | `UIKitCore` iOS 26.1 · `notify_register_dispatch` `0x11be468`<br>`UIKitCore` iOS 27.2 · `notify_register_dispatch` `0x1c483e050` | Confirmado · registro | Leer el estado de cámara lenta de las animaciones del simulador. |
| `com.apple.UIKit.SimulatorWantsEdgeSwipes` | `UIKitCore` iOS 26.1 · `notify_register_dispatch` `0xc84748`<br>`UIKitCore` iOS 27.2 · `notify_register_dispatch` `0x1c42c6708` | Confirmado · registro | Actualizar la preferencia del simulador sobre gestos desde el borde. |
| `com.apple.UIKit.SystemUIServiceUserInterfaceStyleNotification` | `UIKitCore` iOS 26.1 · `notify_register_check` `0x1323a7c`<br>`UIKitCore` iOS 26.1 · `notify_post` `0x1324830`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c49aea94`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c49af7e0` | Confirmado · publicación y registro | Actualizar el estilo de interfaz del servicio de UI del sistema. |
| `com.apple.UIKit.UIScreenEdgePanRecognizerShouldLog` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0xc85f48`<br>`UIKitCore` iOS 27.2 · `CF Darwin AddObserver` `0x1c42c7ee8` | Confirmado · registro | Actualizar el logging del reconocedor de gestos desde el borde. |
| `com.apple.UIKit.SimulatorShakeDarwinNotification` | `CoreSimDeviceIO` host | Probable | Referencia de CoreSimDeviceIO al gesto de sacudir. El rol concreto de esta cadena queda sin resolver. |

## BiometricKit y LocalAuthentication

`BiometricKit` lee el estado de `enrollmentChanged` con `notify_get_state`. Publicar el ID por sí solo no cambia el enrolamiento. Los resultados simulados corresponden a operaciones que están escuchando y pueden depender del sensor o dispositivo.

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.ams.provision-biometrics` | `LaunchDaemons/com.apple.amsaccountsd.plist` iOS 26.1 · `notifyd.matching` | Confirmado · plist | Señalar aprovisionamiento biométrico a Apple Media Services. |
| `com.apple.BiometricKit_Sim.fingerTouch.match` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x1000349ac → 0x1000351cc`<br>`BiometricKit` iOS 26.1 · `CF Darwin AddObserver` `0xed0` | Confirmado · publicación y registro | Simular una coincidencia con Touch ID. |
| `com.apple.BiometricKit_Sim.fingerTouch.nomatch` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x1000349b4 → 0x1000351cc`<br>`BiometricKit` iOS 26.1 · `CF Darwin AddObserver` `0xef0` | Confirmado · publicación y registro | Simular un intento sin coincidencia con Touch ID. |
| `com.apple.BiometricKit_Sim.oyster.match` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x100035064 → 0x1000351cc` | Confirmado · publicación | Simular una coincidencia con el sensor biométrico interno Oyster. |
| `com.apple.BiometricKit_Sim.oyster.nomatch` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x10003506c → 0x1000351cc` | Confirmado · publicación | Simular un intento sin coincidencia con el sensor biométrico interno Oyster. |
| `com.apple.BiometricKit_Sim.pearl.match` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x100034db0 → 0x1000351cc` | Confirmado · publicación | Simular una coincidencia con Face ID. |
| `com.apple.BiometricKit_Sim.pearl.nomatch` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x100034db8 → 0x1000351cc` | Confirmado · publicación | Simular un intento sin coincidencia con Face ID. |
| `com.apple.BiometricKit.enrollmentChanged` | `BiometricKit` iOS 26.1 · `notify_register_check` `0x1690`<br>`SpringBoardUIServices` iOS 27.2 · `notify_register_dispatch` `0x1e2bcd890` | Confirmado · registro | Avisar de un cambio de enrolamiento. El host también maneja estado de notificación para el enrolamiento simulado. |
| `com.apple.BiometricKit.matchOperationStartAttempted` | `LaunchDaemons/com.apple.CoreAuthentication.daemon.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar un intento de iniciar una operación de reconocimiento. |
| `com.apple.BiometricKit.passcodeGracePeriodChanged` | `LaunchDaemons/com.apple.managedconfiguration.profiled.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que cambió el período de gracia del código. |
| `com.apple.LocalAuthentication.ratchet.StateDidChange` | `LaunchDaemons/com.apple.akd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio en el estado interno de LocalAuthentication. |
| `com.apple.LocalAuthentication.ui.dismissed` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0x107a60c`<br>`UIKitCore` iOS 27.2 · `CF Darwin AddObserver` `0x1c46e189c` | Confirmado · registro | Avisar del cierre de la interfaz de autenticación local. |
| `com.apple.LocalAuthentication.ui.presented` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0x107a5e8`<br>`UIKitCore` iOS 27.2 · `CF Darwin AddObserver` `0x1c46e1878` | Confirmado · registro | Avisar de la presentación de la interfaz de autenticación local. |

## CoreSimulator, Simulator.app y bridge iOS

El toggle del indicador de llamada aparece en `postDarwinNotification:error:` de Simulator.app y en un observador del centro Darwin de SpringBoard en ambas versiones.

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.iphonesimulator.toggleincallstatusbar` | `Simulator.app/Simulator` host · `postDarwinNotification:error:` `0x1000355fc`<br>`SpringBoard` iOS 26.1 · `CF Darwin AddObserver` `0x8225d8`<br>`SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x9952ec` | Confirmado · publicación y registro | Alternar el indicador de llamada en la barra de estado. |
| `com.apple.iphonesimulator.triggercloudsync` | `CoreSimulator → iPhoneOS/CoreSimulatorBridge` distribuido · `notify_post` `0x100016424` | Confirmado · publicación | Señalar sincronización de iCloud mediante el bridge del simulador. |
| `com.apple.iphonesimulator.applicationLaunched` | `Simulator.app/Simulator` host | Probable | Posible aviso del bridge tras lanzar una app. |
| `com.apple.iphonesimulator.ready` | `Simulator.app/Simulator` host | Probable | Posible aviso de que el bridge está listo. |
| `com.apple.iphonesimulator.simulateLocation` | `Simulator.app/Simulator` host | Probable | Posible señal del bridge para una ubicación simulada. El canal Darwin y el mecanismo de coordenadas requieren confirmación. |
| `com.apple.iphonesimulator.startSession` | `Simulator.app/Simulator` host | Probable | Posible inicio de sesión del bridge. |

## BackBoard, HID, pantalla y cámara

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.backboard.proximity.changed` | `backboardd` iOS 26.1 · `notify_register_check` `0x10002e394`<br>`backboardd` iOS 26.1 · `notify_post` `0x10002e3b4`<br>`backboardd` iOS 27.2 · `notify_register_check` `0x100020f1c`<br>`backboardd` iOS 27.2 · `notify_post` `0x100020f3c` | Confirmado · publicación y registro | Avisar de un cambio de proximidad. |
| `com.apple.backboardd.backlight.changed` | `UIKitCore` iOS 26.1 · `notify_register_dispatch` `0x4b9dc4`<br>`backboardd` iOS 26.1 · `notify_post` `0x100028820`<br>`backboardd` iOS 27.2 · `notify_register_check` `0x10001cafc`<br>`backboardd` iOS 27.2 · `notify_post` `0x10001cc20` | Confirmado · publicación y registro | Avisar de un cambio en la retroiluminación. |
| `com.apple.backboardd.loggingchanged` | `CoreMotion` iOS 26.1 · `CF Darwin AddObserver` `0x26a880`<br>`CoreMotion` iOS 27.2 · `CF Darwin AddObserver` `0x1e284e9b8` | Confirmado · registro | Avisar de cambios en el logging de BackBoard. |
| `com.apple.backboardd.orientation` | `backboardd` iOS 26.1 · `notify_register_check` `0x10007c118`<br>`backboardd` iOS 26.1 · `notify_post` `0x10007c138`<br>`backboardd` iOS 27.2 · `notify_register_check` `0x10003df98`<br>`backboardd` iOS 27.2 · `notify_post` `0x10003dfb8` | Confirmado · publicación y registro | Actualizar la orientación que comunica BackBoard. |
| `com.apple.backboardd.orientationlock` | `backboardd` iOS 26.1 · `notify_register_check` `0x10007d3a4`<br>`backboardd` iOS 26.1 · `notify_post` `0x10007d3cc`<br>`backboardd` iOS 27.2 · `notify_register_check` `0x10003e218`<br>`backboardd` iOS 27.2 · `notify_post` `0x10003e240` | Confirmado · publicación y registro | Avisar de un cambio en el bloqueo de orientación. |
| `com.apple.backboardd.rawOrientation` | `BackBoardServices` iOS 26.1 · `notify_register_check` `0x398c8`<br>`backboardd` iOS 26.1 · `notify_post` `0x10007c86c`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xbd754`<br>`backboardd` iOS 27.2 · `notify_post` `0x10003e08c` | Confirmado · publicación y registro | Comunicar un cambio en la orientación sin filtrar. |
| `com.apple.backboardd.tetherPrefsNeedUpdate` | `SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0xaa6d4` | Confirmado · registro | Avisar de un cambio o actividad del componente `backboardd.tetherPrefsNeedUpdate`. |
| `com.apple.backboardd.tetherStateChanged` | `SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0xaa6f8` | Confirmado · registro | Posible cambio del estado de conexión física gestionado por BackBoard. |
| `com.apple.backboardd.unambiguousOrientation` | `UIKitCore` iOS 26.1 · `notify_register_check` `0xd1bf00`<br>`backboardd` iOS 26.1 · `notify_post` `0x10007c034`<br>`backboardd` iOS 27.2 · `notify_register_check` `0x10003e144`<br>`backboardd` iOS 27.2 · `notify_post` `0x10003e164` | Confirmado · publicación y registro | Comunicar una orientación determinada. |
| `com.apple.coregraphics.GUIConsoleSessionChanged` | `LaunchDaemons/com.apple.eligibilityd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en la sesión gráfica de consola. |
| `com.apple.iokit.hid.displayStatus` | `LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio en el estado de pantalla de HID. |
| `com.apple.isp.backcamerapower` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar del estado de energía de la cámara trasera. |
| `com.apple.isp.frontcamerapower` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar del estado de energía de la cámara frontal. |
| `com.apple.backboardd.deviceinterfaceorientation` | `CoreSimulator → iPhoneOS/CoreDeviceUtilities` distribuido | Probable | Posible aviso sobre la orientación de interfaz calculada por BackBoard. |

## SpringBoard y estado de bloqueo

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.mobile.keybagd.first_unlock` | `locationd` iOS 26.1 · `notify_register_dispatch` `0x100ec6c7c`<br>`locationd` iOS 27.2 · `notify_register_dispatch` `0x100fc6dd8`<br>`LaunchDaemons/com.apple.assistantd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Señalar el primer desbloqueo del dispositivo. |
| `com.apple.mobile.keybagd.lock_status` | `CoreFoundation` iOS 26.1 · `notify_register_dispatch` `0x188b9c`<br>`CoreFoundation` iOS 27.2 · `notify_register_dispatch` `0x1c02e00c0`<br>`LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Avisar del estado de bloqueo que reporta keybagd. |
| `com.apple.ProximityControl.LockScreenDiscovery` | `LaunchDaemons/com.apple.mediaremoted.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señal de descubrimiento por proximidad en pantalla bloqueada. |
| `com.apple.springboard.ambient.presentation` | `SpringBoard` iOS 26.1 · `notify_register_dispatch` `0x784594`<br>`SpringBoard` iOS 27.2 · `notify_register_dispatch` `0x8e5b60` | Confirmado · registro | Avisar de un cambio de presentación de la interfaz ambiental. |
| `com.apple.springboard.appIconVisibilityPreferencesChanged` | `AXSpringBoardServerInstance` iOS 26.1 · `notify_post` `0x2de78`<br>`SpringBoard` iOS 26.1 · `CF Darwin AddObserver` `0x22fac8`<br>`AXSpringBoardServerInstance` iOS 27.2 · `notify_post` `0x32c7c`<br>`SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x2da9bc` | Confirmado · publicación y registro | Avisar de cambios en preferencias de visibilidad de iconos. |
| `com.apple.springboard.atc.wsyncnotify` | `SpringBoard` iOS 26.1 · `notify_register_dispatch` `0x422be0`<br>`SpringBoard` iOS 27.2 · `notify_register_dispatch` `0x5080b8` | Confirmado · registro | Señal interna de sincronización relacionada con ATC. |
| `com.apple.springboard.autolockfired` | `SpringBoardServices` iOS 26.1 · `notify_register_dispatch` `0x43ad8`<br>`SpringBoardServices` iOS 26.1 · `notify_post` `0x43c1c`<br>`SpringBoardServices` iOS 27.2 · `notify_register_dispatch` `0x1d67d277c`<br>`SpringBoardServices` iOS 27.2 · `notify_post` `0x1d67d28c0` | Confirmado · publicación y registro | Señalar que se disparó el bloqueo automático. |
| `com.apple.springboard.DeviceLockStatusChanged` | `SpringBoardFoundation` iOS 26.1 · `CF Darwin Post` `0x1a14c`<br>`SpringBoardFoundation` iOS 27.2 · `CF Darwin Post` `0x1f09154e0` | Confirmado · publicación | Avisar de un cambio de bloqueo del equipo. |
| `com.apple.springboard.deviceWillShutDown` | `SpringBoard` iOS 26.1 · `CF Darwin Post` `0x745d8c`<br>`SpringBoard` iOS 27.2 · `CF Darwin Post` `0x88fad0` | Confirmado · publicación | Avisar de un apagado inminente del dispositivo. |
| `com.apple.springboard.display-identifiers.changed` | `SpringBoard` iOS 26.1 · `notify_post` `0x3b2b44`<br>`SpringBoardServices` iOS 26.1 · `notify_register_dispatch` `0x4fe80`<br>`SpringBoard` iOS 27.2 · `notify_post` `0x484da8`<br>`SpringBoardServices` iOS 27.2 · `notify_register_dispatch` `0x1d67ded48` | Confirmado · publicación y registro | Avisar de cambios en los identificadores de pantallas o de elementos mostrados. |
| `com.apple.springboard.finishedstartup` | `SpringBoard` iOS 26.1 · `notify_register_check` `0xa1e7c`<br>`SpringBoard` iOS 26.1 · `notify_post` `0xa1ea4`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xacfb0`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xacfd8`<br>`LaunchDaemons/com.apple.mobiletimerd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · publicación y registro y plist | Avisar de que SpringBoard terminó de iniciar. |
| `com.apple.springboard.hasBlankedScreen` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0xe060b0`<br>`backboardd` iOS 26.1 · `notify_post` `0x10001e048`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xa5e1c4`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xa5e3f4`<br>`LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · publicación y registro y plist | Señalar que SpringBoard apagó o vació la pantalla. |
| `com.apple.springboard.HasSeenACaseLatchCoverNotification` | `SpringBoard` iOS 26.1 · `CF Darwin Post` `0xb3930`<br>`CoreMotion` iOS 26.1 · `CF Darwin AddObserver` `0x27493c`<br>`SpringBoard` iOS 27.2 · `CF Darwin Post` `0xbc7a4`<br>`CoreMotion` iOS 27.2 · `CF Darwin AddObserver` `0x1e2858170` | Confirmado · publicación y registro | Señal interna relacionada con la detección o aviso de una cubierta con cierre. |
| `com.apple.springboard.homescreenunlocked` | `SpringBoard` iOS 26.1 · `notify_register_check` `0xa5a88`<br>`SpringBoard` iOS 26.1 · `notify_post` `0xa5b28`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xaf184`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xaf224` | Confirmado · publicación y registro | Avisar de que se desbloqueó la pantalla de inicio. |
| `com.apple.springboard.iconStateChanged` | `SpringBoard` iOS 26.1 · `CF Darwin Post` `0x1a3e94`<br>`SpringBoard` iOS 27.2 · `CF Darwin Post` `0x239924` | Confirmado · publicación | Avisar de que cambió el estado de los iconos de inicio. |
| `com.apple.springboard.lock-with-force-biolockout` | `SpringBoard` iOS 26.1 · `notify_post` `0x89105c`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xa12f28` | Confirmado · publicación | Señal de bloqueo de SpringBoard con bloqueo biométrico. |
| `com.apple.springboard.lockcomplete` | `SpringBoard` iOS 26.1 · `notify_register_check` `0x899d2c`<br>`SpringBoard` iOS 26.1 · `notify_post` `0x899dd4`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xa1cd58`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xa1ce00` | Confirmado · publicación y registro | Avisar de que se completó el bloqueo. |
| `com.apple.springboard.lockstate` | `AccessibilityUtilities` iOS 26.1 · `notify_register_check` `0x13078`<br>`AccessibilityUtilities` iOS 27.2 · `notify_register_check` `0x1c89ccbe4`<br>`LaunchDaemons/com.apple.CoreAuthentication.daemon.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Avisar de un cambio en el estado de bloqueo de SpringBoard. |
| `com.apple.springboard.nowPlayingAppChanged` | `SpringBoard` iOS 26.1 · `CF Darwin Post` `0xb64ec`<br>`SpringBoard` iOS 27.2 · `CF Darwin Post` `0x293240` | Confirmado · publicación | Avisar de que cambió la app que está reproduciendo contenido. |
| `com.apple.springboard.passcodeLockedOrBlocked` | `AccessibilityUtilities` iOS 26.1 · `notify_register_check` `0x130f8`<br>`SpringBoardFoundation` iOS 26.1 · `notify_post` `0x8c190`<br>`AccessibilityUtilities` iOS 27.2 · `notify_register_check` `0x1c89ccc4c`<br>`SpringBoardFoundation` iOS 27.2 · `notify_post` `0x1f09ad838` | Confirmado · publicación y registro | Avisar del estado de bloqueo o restricción relacionado con el código. |
| `com.apple.springboard.ringerstate` | `SpringBoard` iOS 26.1 · `notify_register_check` `0x8f32e0`<br>`SpringBoard` iOS 26.1 · `notify_post` `0x8f3360`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xa93b7c`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xa93bfc` | Confirmado · publicación y registro | Avisar de un cambio en el estado del timbre. |
| `com.apple.springboard.screenchanged` | `SpringBoardFoundation` iOS 26.1 · `notify_register_dispatch` `0x1d358`<br>`SpringBoardFoundation` iOS 26.1 · `notify_post` `0x1d49c`<br>`SpringBoardServices` iOS 27.2 · `notify_register_dispatch` `0x1d6788ad4`<br>`SpringBoardServices` iOS 27.2 · `notify_post` `0x1d6788c18` | Confirmado · publicación y registro | Avisar de un cambio relacionado con la pantalla. |
| `com.apple.springboard.setupsnapshotremoved` | `SpringBoard` iOS 26.1 · `CF Darwin Post` `0x2d8318`<br>`SpringBoard` iOS 27.2 · `CF Darwin Post` `0x383f1c` | Confirmado · publicación | Avisar de que se retiró la captura del proceso de configuración. |
| `com.apple.springboard.showingAlertItem` | `UIKitCore` iOS 26.1 · `notify_register_check` `0x119ba48`<br>`UIKitCore` iOS 27.2 · `notify_register_check` `0x1c4819558` | Confirmado · registro | Señalar la presentación de una alerta de SpringBoard. |
| `com.apple.springboard.systemActionConfigurationChanged` | `AXSpringBoardServerInstance` iOS 27.2 · `CF Darwin Post` `0x1bf30` | Confirmado · publicación | Avisar de cambios en la configuración de una acción del sistema. |
| `com.apple.springboard.trackAlertWindowPositionPrefsChanged` | `SpringBoard` iOS 26.1 · `CF Darwin AddObserver` `0x623214`<br>`SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x748d48` | Confirmado · registro | Posible cambio de preferencias de seguimiento de posición de ventanas de alerta. |
| `com.apple.springboard.volumestate` | `SpringBoard` iOS 26.1 · `notify_register_check` `0x9a25c`<br>`SpringBoard` iOS 26.1 · `notify_post` `0x9a270`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0xa2fa8`<br>`SpringBoard` iOS 27.2 · `notify_post` `0xa2fbc` | Confirmado · publicación y registro | Avisar de un cambio en el estado del volumen. |
| `com.apple.springboardservices.eventobserver.internalSBSEventObserverEventDimmed` | `AXSpringBoardServerInstance` iOS 26.1 · `CF Darwin AddObserver` `0x2ad4`<br>`AXSpringBoardServerInstance` iOS 27.2 · `CF Darwin AddObserver` `0x2b04` | Confirmado · registro | Avisar de un cambio o actividad del componente `springboardservices.eventobserver.internalSBSEventObserverEventDimmed`. |
| `com.apple.springboard.workspaceInternalSettingsChanged` | `SpringBoardFoundation` iOS 27.2 | Probable | Posible cambio de ajustes internos del espacio de trabajo de SpringBoard. |

## Accesibilidad, Dynamic Type y subtítulos

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `ApplePreferredContentSizeCategoryChangedNotification` | `LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio en la categoría preferida de Dynamic Type. |
| `com.apple.accessibility.application.status` | `Accessibility` iOS 27.2 · `CF Darwin AddObserver` `0x1e698fde8` | Confirmado · registro | Señal de accesibilidad relativa a `application.status`. |
| `com.apple.Accessibility.AXAskRestrictionDidChange` | `AccessibilitySharedSupport` iOS 27.2 · `notify_post` `0x1fe01bdd4`<br>`AccessibilitySharedSupport` iOS 27.2 · `notify_register_dispatch` `0x1fe01e854` | Confirmado · publicación y registro | Avisar de que cambió una restricción de accesibilidad. |
| `com.apple.accessibility.cache.allows.notification` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179939c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `allows.notification`. |
| `com.apple.accessibility.cache.alwaysshowvolume` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178f11c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `alwaysshowvolume`. |
| `com.apple.accessibility.cache.app.ax` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin Post` `0x1d178405c`<br>`libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1788354` | Confirmado · publicación y registro | Invalidar o refrescar la caché de accesibilidad por app. |
| `com.apple.accessibility.cache.apple.tv.live.tv.buttons` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c46c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `apple.tv.live.tv.buttons`. |
| `com.apple.accessibility.cache.apple.tv.simple.gestures` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c348` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `apple.tv.simple.gestures`. |
| `com.apple.accessibility.cache.AppleTVRemoteClickpadTapsForDirectionalNavigationEnabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c5e0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AppleTVRemoteClickpadTapsForDirectionalNavigationEnabled`. |
| `com.apple.accessibility.cache.AppleTVScaledUIEnabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c754` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AppleTVScaledUIEnabled`. |
| `com.apple.accessibility.cache.assistivetouch.useextendedkeyboardpredictions` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178754c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `assistivetouch.useextendedkeyboardpredictions`. |
| `com.apple.accessibility.cache.ast` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1785ca4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `ast`. |
| `com.apple.accessibility.cache.attention.awareness` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178b900` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `attention.awareness`. |
| `com.apple.accessibility.cache.audit.inspection.mode` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17917a4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `audit.inspection.mode`. |
| `com.apple.accessibility.cache.AutomaticSubtitlesShowWhenLanguageMismatch` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179cef8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AutomaticSubtitlesShowWhenLanguageMismatch`. |
| `com.apple.accessibility.cache.automation.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1790cb4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `automation.enabled`. |
| `com.apple.accessibility.cache.automation.hitpoint_warping.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17910d4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `automation.hitpoint_warping.enabled`. |
| `com.apple.accessibility.cache.automation.localized.lookup` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1791310` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `automation.localized.lookup`. |
| `com.apple.accessibility.cache.AutomationSubtitlesShowOnSkipBack` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179d1e0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AutomationSubtitlesShowOnSkipBack`. |
| `com.apple.accessibility.cache.AutomationSubtitlesShowWhenMuted` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179d06c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AutomationSubtitlesShowWhenMuted`. |
| `com.apple.accessibility.cache.ax` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin Post` `0x1d177fec4`<br>`libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1787f70` | Confirmado · publicación y registro | Invalidar o refrescar la caché central de accesibilidad. |
| `com.apple.accessibility.cache.AXSCacheAppSwitcherAutoSelectNotification` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1792968` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AXSCacheAppSwitcherAutoSelectNotification`. |
| `com.apple.accessibility.cache.AXSCacheVoiceOverSpeakTimeOnWakeNotification` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1792680` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AXSCacheVoiceOverSpeakTimeOnWakeNotification`. |
| `com.apple.accessibility.cache.AXSCacheWalkieTalkieTapToTalkNotification` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17927f4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AXSCacheWalkieTalkieTapToTalkNotification`. |
| `com.apple.accessibility.cache.AXSUSBRMDisablersNotification` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c878` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `AXSUSBRMDisablersNotification`. |
| `com.apple.accessibility.cache.braille.input.connection.changed` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179b380` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `braille.input.connection.changed`. |
| `com.apple.accessibility.cache.captioning` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin Post` `0x1d178d684`<br>`libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1e44` | Confirmado · publicación y registro | Refrescar la caché de ajustes de subtítulos. |
| `com.apple.accessibility.cache.carplay.enhance.text.legibility` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1795230` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `carplay.enhance.text.legibility`. |
| `com.apple.accessibility.cache.clarityui` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17891e8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `clarityui`. |
| `com.apple.accessibility.cache.classic.invert.colors` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178c608` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `classic.invert.colors`. |
| `com.apple.accessibility.cache.clip.tracer.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1791a98` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `clip.tracer.enabled`. |
| `com.apple.accessibility.cache.command.and.control` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178965c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `command.and.control`. |
| `com.apple.accessibility.cache.command.and.control.carplay` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1789848` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `command.and.control.carplay`. |
| `com.apple.accessibility.cache.darken.system.colors.enabled` | `LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Refrescar la caché del ajuste de oscurecimiento de colores del sistema. |
| `com.apple.accessibility.cache.differentiate.without.color` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1ea4`<br>`LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Refrescar la caché del ajuste Diferenciar sin color. |
| `com.apple.accessibility.cache.displayfilter.showinitialalert` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178d358` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `displayfilter.showinitialalert`. |
| `com.apple.accessibility.cache.dwell.control` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1786308` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `dwell.control`. |
| `com.apple.accessibility.cache.dwell.keyboardcontinuouspath` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1787c48` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `dwell.keyboardcontinuouspath`. |
| `com.apple.accessibility.cache.earpiece.noise` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178eb8c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `earpiece.noise`. |
| `com.apple.accessibility.cache.enhance.background.contrast` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1ec4`<br>`LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Refrescar la caché del contraste de fondo. |
| `com.apple.accessibility.cache.enhance.text.legibility` | `LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Refrescar la caché de legibilidad del texto. |
| `com.apple.accessibility.cache.extendedvoiceisolationmodes` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178d820` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `extendedvoiceisolationmodes`. |
| `com.apple.accessibility.cache.FaceTimeCaptions` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1783074` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `FaceTimeCaptions`. |
| `com.apple.accessibility.cache.forcetouch.enabled.changed` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179834c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `forcetouch.enabled.changed`. |
| `com.apple.accessibility.cache.forcetouch.sensitivity.changed` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1798680` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `forcetouch.sensitivity.changed`. |
| `com.apple.accessibility.cache.forcetouch.timing.changed` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17984c4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `forcetouch.timing.changed`. |
| `com.apple.accessibility.cache.full.keyboard.access` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1789a34` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `full.keyboard.access`. |
| `com.apple.accessibility.cache.full.keyboard.access.focus.ring` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1789c60` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `full.keyboard.access.focus.ring`. |
| `com.apple.accessibility.cache.full.keyboard.access.passthrough.mode` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1789dd4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `full.keyboard.access.passthrough.mode`. |
| `com.apple.accessibility.cache.gax.haspasscode` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178ade0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `gax.haspasscode`. |
| `com.apple.accessibility.cache.generic.accessibility.client` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1789048` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `generic.accessibility.client`. |
| `com.apple.accessibility.cache.grayscale` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1f14` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `grayscale`. |
| `com.apple.accessibility.cache.guided.access` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178aa98` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `guided.access`. |
| `com.apple.accessibility.cache.guided.access.via.mdm` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178ac6c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `guided.access.via.mdm`. |
| `com.apple.accessibility.cache.hac.audio` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178f290` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hac.audio`. |
| `com.apple.accessibility.cache.HasActive2DBrailleDisplay` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17922e0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `HasActive2DBrailleDisplay`. |
| `com.apple.accessibility.cache.hearing.aid.paired` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178ecc0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hearing.aid.paired`. |
| `com.apple.accessibility.cache.homebuttonassistant` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178f8b4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `homebuttonassistant`. |
| `com.apple.accessibility.cache.hovertext` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1793b70` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hovertext`. |
| `com.apple.accessibility.cache.hovertext.backgroundopacity.change` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17944ac` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hovertext.backgroundopacity.change`. |
| `com.apple.accessibility.cache.hovertext.displaymode.change` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1794690` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hovertext.displaymode.change`. |
| `com.apple.accessibility.cache.hovertext.fontsize.change` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179424c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hovertext.fontsize.change`. |
| `com.apple.accessibility.cache.hovertext.typing` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1793ca4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hovertext.typing`. |
| `com.apple.accessibility.cache.hovertext.typing.displaymode.change` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1793e18` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `hovertext.typing.displaymode.change`. |
| `com.apple.accessibility.cache.internal.axinspector` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178c088` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `internal.axinspector`. |
| `com.apple.accessibility.cache.internal.crashonvalidationerrors` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178c494` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `internal.crashonvalidationerrors`. |
| `com.apple.accessibility.cache.internal.logvalidationerrors` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178c1ac` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `internal.logvalidationerrors`. |
| `com.apple.accessibility.cache.internal.reportvalidationerrors` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178c320` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `internal.reportvalidationerrors`. |
| `com.apple.accessibility.cache.invert.colors` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d177f960`<br>`LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Refrescar la caché del ajuste Invertir colores. |
| `com.apple.accessibility.cache.isolated.tree.mode` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179afac` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `isolated.tree.mode`. |
| `com.apple.accessibility.cache.large.text.change` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178e3f4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `large.text.change`. |
| `com.apple.accessibility.cache.livespeech` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1794834` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `livespeech`. |
| `com.apple.accessibility.cache.loc.caption.mode.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1790fb0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `loc.caption.mode.enabled`. |
| `com.apple.accessibility.cache.lock.to.end.call` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178e5b4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `lock.to.end.call`. |
| `com.apple.accessibility.cache.lower.case.keyboard.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1798860` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `lower.case.keyboard.enabled`. |
| `com.apple.accessibility.cache.mix.to.uplink.notification` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179d66c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `mix.to.uplink.notification`. |
| `com.apple.accessibility.cache.mono.audio` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1e64` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `mono.audio`. |
| `com.apple.accessibility.cache.nocturne.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1791904` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `nocturne.enabled`. |
| `com.apple.accessibility.cache.passcode.purchases` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178bb00` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `passcode.purchases`. |
| `com.apple.accessibility.cache.pencil.extended.squeeze.range` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1783a84` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pencil.extended.squeeze.range`. |
| `com.apple.accessibility.cache.performance.testing.mode` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1783280` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `performance.testing.mode`. |
| `com.apple.accessibility.cache.perl.auth.haptics` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178b348` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `perl.auth.haptics`. |
| `com.apple.accessibility.cache.pointer.allow.app.customization` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17995b8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.allow.app.customization`. |
| `com.apple.accessibility.cache.pointer.auto.hide` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1799d08` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.auto.hide`. |
| `com.apple.accessibility.cache.pointer.auto.hide.duration` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1799e70` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.auto.hide.duration`. |
| `com.apple.accessibility.cache.pointer.control` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17864ec` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.control`. |
| `com.apple.accessibility.cache.pointer.effect.scaling` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1799850` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.effect.scaling`. |
| `com.apple.accessibility.cache.pointer.increased.contrast` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1799b94` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.increased.contrast`. |
| `com.apple.accessibility.cache.pointer.inertia` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179972c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.inertia`. |
| `com.apple.accessibility.cache.pointer.scale.with.zoom.level` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179acbc` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.scale.with.zoom.level`. |
| `com.apple.accessibility.cache.pointer.size.multiplier` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17999cc` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.size.multiplier`. |
| `com.apple.accessibility.cache.pointer.stroke.color` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179a1f0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.stroke.color`. |
| `com.apple.accessibility.cache.pointer.stroke.color.width` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179a030` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.stroke.color.width`. |
| `com.apple.accessibility.cache.pointer.voiceover.option` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179a7c8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pointer.voiceover.option`. |
| `com.apple.accessibility.cache.prefer.action.slider.alternative.status` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1f34` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `prefer.action.slider.alternative.status`. |
| `com.apple.accessibility.cache.prefers.horizontal.text` | `LaunchDaemons/com.apple.peopled.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Refrescar la caché de la preferencia por texto horizontal. |
| `com.apple.accessibility.cache.pse.mitigation` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179be18` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pse.mitigation`. |
| `com.apple.accessibility.cache.pse.source.copy.debugging` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c058` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pse.source.copy.debugging`. |
| `com.apple.accessibility.cache.pse.visual.debugging` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179c1c0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `pse.visual.debugging`. |
| `com.apple.accessibility.cache.quick.speak` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1e84` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `quick.speak`. |
| `com.apple.accessibility.cache.quick.speak.highlight.text` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178fd70` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `quick.speak.highlight.text`. |
| `com.apple.accessibility.cache.reduce.highlighting.effects.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1f78` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `reduce.highlighting.effects.enabled`. |
| `com.apple.accessibility.cache.reduce.motion` | `LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Refrescar la caché del ajuste Reducir movimiento. |
| `com.apple.accessibility.cache.reduce.motion.autoplay.animated.images` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1795c50` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `reduce.motion.autoplay.animated.images`. |
| `com.apple.accessibility.cache.reduce.motion.autoplay.messages.effects` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1795fa0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `reduce.motion.autoplay.messages.effects`. |
| `com.apple.accessibility.cache.reduce.motion.reduce.slide.transitions` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a1ee4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `reduce.motion.reduce.slide.transitions`. |
| `com.apple.accessibility.cache.resting.home.button.unlock` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178bdac` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `resting.home.button.unlock`. |
| `com.apple.accessibility.cache.resting.pearl.unlock` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178b608` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `resting.pearl.unlock`. |
| `com.apple.accessibility.cache.rosebud.logging.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179d354` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `rosebud.logging.enabled`. |
| `com.apple.accessibility.cache.secure.intent.provider` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1787110` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `secure.intent.provider`. |
| `com.apple.accessibility.cache.show.audio.transcriptions` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179b16c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `show.audio.transcriptions`. |
| `com.apple.accessibility.cache.siri.semantic.context.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17914d4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `siri.semantic.context.enabled`. |
| `com.apple.accessibility.cache.softwaretty` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178f54c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `softwaretty`. |
| `com.apple.accessibility.cache.speak.this` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17908b8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `speak.this`. |
| `com.apple.accessibility.cache.speak.this.highlight.visible` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1790ae0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `speak.this.highlight.visible`. |
| `com.apple.accessibility.cache.speech.settings.disabled.by.mc` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d178fa70` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `speech.settings.disabled.by.mc`. |
| `com.apple.accessibility.cache.speech.synth.options` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179d4e4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `speech.synth.options`. |
| `com.apple.accessibility.cache.switch.control` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17868a4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `switch.control`. |
| `com.apple.accessibility.cache.switch.control.keyboardcontinuouspath` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1787df0` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `switch.control.keyboardcontinuouspath`. |
| `com.apple.accessibility.cache.switch.control.useextendedkeyboardpredictions` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1787468` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `switch.control.useextendedkeyboardpredictions`. |
| `com.apple.accessibility.cache.ui.focus.ring` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1789fb8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `ui.focus.ring`. |
| `com.apple.accessibility.cache.use.prominent.focus.indicators` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17976e4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `use.prominent.focus.indicators`. |
| `com.apple.accessibility.cache.use.single.system.color.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1797858`<br>`libAccessibility.dylib` iOS 27.2 · `CF Darwin Post` `0x1d1797b2c` | Confirmado · publicación y registro | Refrescar el ajuste de accesibilidad de color único del sistema. |
| `com.apple.accessibility.cache.VibrationDisabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17981bc` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `VibrationDisabled`. |
| `com.apple.accessibility.cache.visual.alert` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1791c6c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `visual.alert`. |
| `com.apple.accessibility.cache.vo.screen.curtain` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17931e8` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `vo.screen.curtain`. |
| `com.apple.accessibility.cache.vo.user.has.read.no.home.button.gesture` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179307c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `vo.user.has.read.no.home.button.gesture`. |
| `com.apple.accessibility.cache.voiceover.speak.under.pointer` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179a988` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `voiceover.speak.under.pointer`. |
| `com.apple.accessibility.cache.vot` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17a2840` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `vot`. |
| `com.apple.accessibility.cache.vot.volume` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179335c` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `vot.volume`. |
| `com.apple.accessibility.cache.watch.control.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179bc78` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `watch.control.enabled`. |
| `com.apple.accessibility.cache.watch.quickactions.banner.appearance` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179bb04` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `watch.quickactions.banner.appearance`. |
| `com.apple.accessibility.cache.watch.quickactions.state` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179b860` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `watch.quickactions.state`. |
| `com.apple.accessibility.cache.watch.typetosiri.enabled` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d179b6ec` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `watch.typetosiri.enabled`. |
| `com.apple.accessibility.cache.zoom` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1794d18` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `zoom`. |
| `com.apple.accessibility.cache.zoom.readyForObservers` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1794f28` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `zoom.readyForObservers`. |
| `com.apple.accessibility.cache.zoom.smoothscaling` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1794be4` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `zoom.smoothscaling`. |
| `com.apple.accessibility.cache.zoom.speakunderfinger` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d1794a10` | Confirmado · registro | Invalidar o refrescar la caché de accesibilidad de `zoom.speakunderfinger`. |
| `com.apple.accessibility.classic.wob.status` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios del estado de inversión clásica. |
| `com.apple.accessibility.commandandcontrol.status` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios de estado de Control por voz. |
| `com.apple.accessibility.enhance.background.contrast.status` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios del ajuste de contraste de fondo. |
| `com.apple.accessibility.floatingUI.hideAssertion.acquire` | `AccessibilitySharedUISupport` iOS 27.2 · `notify_register_dispatch` `0x245d04938` | Confirmado · registro | Señalar la adquisición de una solicitud para ocultar la UI flotante de accesibilidad. |
| `com.apple.accessibility.floatingUI.hideAssertion.release` | `AccessibilitySharedUISupport` iOS 27.2 · `notify_register_check` `0x245d044ec`<br>`AccessibilitySharedUISupport` iOS 27.2 · `notify_post` `0x245d04508` | Confirmado · publicación y registro | Señalar la liberación de una solicitud para ocultar la UI flotante de accesibilidad. |
| `com.apple.accessibility.guidedaccess.restrictedForAAC` | `AccessibilityUtilities` iOS 27.2 · `notify_register_check` `0x1c89e1298` | Confirmado · registro | Avisar de una restricción de Acceso guiado relacionada con AAC. |
| `com.apple.accessibility.guidedaccess.session.active` | `AccessibilityUtilities` iOS 26.1 · `notify_register_check` `0x3ee4`<br>`AccessibilityUtilities` iOS 27.2 · `notify_register_check` `0x1c89bd78c` | Confirmado · registro | Avisar de la actividad de una sesión de Acceso guiado. |
| `com.apple.accessibility.needs.camera.cache` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d17868cc` | Confirmado · registro | Señal de accesibilidad relativa a `needs.camera.cache`. |
| `com.apple.accessibility.pointer.increased.contrast` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios del contraste aumentado del puntero. |
| `com.apple.accessibility.prefers.horizontal.text` | `LaunchDaemons/com.apple.calaccessd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios de la preferencia por texto horizontal. |
| `com.apple.accessibility.reduce.motion.status` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios del ajuste Reducir movimiento. |
| `com.apple.accessibility.reduce.white.point` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios del ajuste Reducir punto blanco. |
| `com.apple.accessibility.system.ui.process.load.invert.bundles` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin AddObserver` `0x1d177f16c`<br>`libAccessibility.dylib` iOS 27.2 · `CF Darwin Post` `0x1d177f2d4` | Confirmado · publicación y registro | Solicitar que un proceso de UI cargue recursos de inversión de color. |
| `com.apple.accessibility.voiceovertouch.status` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios de estado de VoiceOver. |
| `com.apple.accessibility.zoomtouch.status` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios de estado de Zoom. |
| `com.apple.kvs.store-did-change.com.apple.accessibility.livespeech` | `LaunchDaemons/com.apple.voicebankingd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios sincronizados en la configuración de Habla en vivo. |
| `com.apple.livespeech.localprefschanged` | `LaunchDaemons/com.apple.voicebankingd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios locales en preferencias de Habla en vivo. |
| `com.apple.mediaaccessibility.audibleMediaSettingsChanged` | `MediaAccessibility` iOS 26.1 · `CF Darwin AddObserver` `0x9658`<br>`MediaAccessibility` iOS 27.2 · `CF Darwin AddObserver` `0x1d587937c` | Confirmado · registro | Avisar de cambios en los ajustes de accesibilidad de audio. |
| `com.apple.mediaaccessibility.captionAppearanceSettingsChanged` | `MediaAccessibility` iOS 26.1 · `CF Darwin AddObserver` `0x9638`<br>`MediaAccessibility` iOS 27.2 · `CF Darwin AddObserver` `0x1d587935c` | Confirmado · registro | Avisar de cambios en el estilo de los subtítulos. |
| `com.apple.mediaaccessibility.displayFilterSettingsChanged` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en filtros visuales de accesibilidad. |
| `com.apple.mobileipod.notify.MovieClosedCaptioningEnabledSetting` | `libAccessibility.dylib` iOS 27.2 · `CF Darwin Post` `0x1d178d668` | Confirmado · publicación | Avisar del ajuste de subtítulos de vídeo. |
| `com.apple.SynthesisProvider.updatedVoices` | `LaunchDaemons/com.apple.accessibility.axassetsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que cambió el inventario de voces del sintetizador. |
| `com.apple.voiceservices.notification.voice-update` | `LaunchDaemons/com.apple.assistantd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de una actualización de voz en VoiceServices. |
| `UIAccessibilityInvertColorsChanged` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio de Invertir colores. |
| `com.apple.accessibility.asssistive.touch.status` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible aviso de cambios de AssistiveTouch. Se conserva la grafía del binario. |
| `com.apple.accessibility.fullkeyboardaccess.status` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible aviso de cambios de Acceso total con teclado. |
| `com.apple.accessibility.guidedaccess.status` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible aviso de cambios del estado de Acceso guiado. |
| `com.apple.accessibility.haptic.music.status.changed` | `MediaAccessibility` iOS 27.2 | Probable | Posible aviso de cambios en Música háptica. |
| `com.apple.accessibility.live.captions.preference.changed` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible aviso de cambios en preferencias de subtítulos en vivo. |
| `com.apple.accessibility.livecaptions.enabled` | `AccessibilityUtilities` iOS 26.1 y iOS 27.2 | Probable | Posible aviso de activación de subtítulos en vivo. |
| `com.apple.accessibility.monoaudio.status` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible aviso de cambios del ajuste de audio mono. |
| `com.apple.accessibility.shake.to.undo.disabled` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible cambio del ajuste Sacudir para deshacer. |
| `com.apple.accessibility.voiceover.launched` | `libAccessibility.dylib` iOS 27.2 | Probable | Posible aviso de inicio de VoiceOver. |

## Energía, presión térmica, memoria y almacenamiento

`CoreSimulator` expone `simulateMemoryWarning` y separa esa operación de `postDarwinNotification:error:`. Las cadenas de presión de memoria de esta sección quedan como probables. La inspección no confirmó un Darwin ID que reproduzca el aviso de memoria de CoreSimulator.

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.cloud.quota.simulate.vfs.almostfull` | `LaunchDaemons/com.apple.ind.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señal interna de simulación de almacenamiento VFS casi lleno. |
| `com.apple.cloud.quota.simulate.vfs.notfull` | `LaunchDaemons/com.apple.ind.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señal interna de simulación de almacenamiento VFS con espacio. |
| `com.apple.powermanagement.systempowerstate` | `LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en el estado de energía del sistema. |
| `com.apple.system.accpowersources.attach` | `LaunchDaemons/com.apple.liveactivitiesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar la conexión de una fuente de energía de accesorio. |
| `com.apple.system.accpowersources.source` | `LaunchDaemons/com.apple.liveactivitiesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio de fuente de energía de accesorio. |
| `com.apple.system.console_mode_changed` | `SpringBoard` iOS 26.1 · `notify_register_dispatch` `0x5b2884`<br>`SpringBoard` iOS 27.2 · `notify_register_dispatch` `0x6d2084` | Confirmado · registro | Avisar de un cambio en el modo de consola. |
| `com.apple.system.lowpowermode` | `SpringBoard` iOS 26.1 · `notify_register_dispatch` `0xa1ac4`<br>`SpringBoard` iOS 27.2 · `notify_register_dispatch` `0xaa5a8`<br>`LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Avisar de un cambio del modo de bajo consumo. |
| `com.apple.system.powersources.criticallevel` | `LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar batería en nivel crítico. |
| `com.apple.system.powersources.percent` | `LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio en el porcentaje de batería. |
| `com.apple.system.powersources.source` | `UserNotificationsCore` iOS 26.1 · `notify_register_dispatch` `0x67678`<br>`locationd` iOS 27.2 · `notify_register_dispatch` `0x1008798c0`<br>`LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Avisar de un cambio de fuente de alimentación. |
| `com.apple.system.powersources.timeremaining` | `SpringBoard` iOS 26.1 · `notify_register_dispatch` `0x24b7c`<br>`SpringBoard` iOS 27.2 · `notify_register_dispatch` `0x7e099c` | Confirmado · registro | Avisar de cambios en la estimación de batería restante. |
| `com.apple.system.thermalpressurelevel.cold` | `LaunchDaemons/com.apple.dasd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señal del estado térmico frío. |
| `com.apple.coremedia.fiqcfo.memorypressure.async.shared` | `cache arm64 iOS 27.2` cadena binaria en la región de MediaToolbox | Probable | Posible señal diagnóstica de presión térmica o de memoria. El efecto queda por comprobar. |
| `com.apple.libcache.memorypressure` | `cache arm64 iOS 27.2` cadena binaria en la región de libcache.dylib | Probable | Posible señal diagnóstica de presión térmica o de memoria. El efecto queda por comprobar. |
| `com.apple.system.thermalpressurelevel` | `WebKit` iOS 27.2 | Probable | Posible actualización del nivel de presión térmica. |
| `com.apple.UIKit._UIReusePool.memoryPressureResponse` | `UIKitCore` iOS 26.1 y iOS 27.2 | Probable | Referencia interna de UIKit a la respuesta a presión de memoria. Puede identificar un mecanismo interno. |

## Ciclo de vida, instalación y preferencias del sistema

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `AppleDatePreferencesChangedNotification` | `LaunchDaemons/com.apple.assistantd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en preferencias de fecha. |
| `AppleLanguagePreferencesChangedNotification` | `LaunchDaemons/com.apple.Maps.pushdaemon.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en preferencias de idioma. |
| `AppleNumberPreferencesChangedNotification` | `LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en los formatos numéricos. |
| `AppleTimePreferencesChangedNotification` | `LaunchDaemons/com.apple.chronod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en preferencias de hora. |
| `com.apple.appprotection.change` | `LaunchDaemons/com.apple.liveactivitiesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en la protección de una app. |
| `com.apple.appprotection.change.hidden` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en el estado oculto de una app. |
| `com.apple.appprotection.change.locked` | `LaunchDaemons/com.apple.calaccessd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en el estado bloqueado de una app. |
| `com.apple.CFPreferences._domainsChangedExternally` | `CoreFoundation` iOS 26.1 · `notify_register_dispatch` `0xeb83c`<br>`CoreFoundation` iOS 26.1 · `notify_post` `0x19cef8`<br>`CoreFoundation` iOS 27.2 · `notify_register_dispatch` `0x1c023eb60`<br>`CoreFoundation` iOS 27.2 · `notify_post` `0x1c02f4d18` | Confirmado · publicación y registro | Avisar de que cambiaron dominios de preferencias desde otro proceso. |
| `com.apple.CoreAnimation.CAWindowServer.SecureModeViolation` | `backboardd` iOS 26.1 · `notify_register_dispatch` `0x100055278`<br>`backboardd` iOS 27.2 · `notify_register_dispatch` `0x10002cac0` | Confirmado · registro | Avisar de un cambio o actividad del componente `CoreAnimation.CAWindowServer.SecureModeViolation`. |
| `com.apple.datamigrator.migrationDidFinish` | `LaunchDaemons/com.apple.tvremoted.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que terminó una migración de datos. |
| `com.apple.DeviceAccess.authorizationUpdated` | `UserNotificationsCore` iOS 27.2 · `notify_register_dispatch` `0x20f76e93c`<br>`LaunchDaemons/com.apple.usernotificationsd.plist` iOS 27.2 · `notifyd.matching` | Confirmado · registro y plist | Avisar de que cambió una autorización de DeviceAccess. |
| `com.apple.fitness.FitnessAppInstalled` | `LaunchDaemons/com.apple.fitcore.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de la instalación de Fitness. |
| `com.apple.gms.availability.notification` | `SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x25fa24` | Confirmado · registro | Avisar de un cambio o actividad del componente `gms.availability.notification`. |
| `com.apple.itunesstored.RentalAdded` | `SpringBoard` iOS 26.1 · `CF Darwin AddObserver` `0x20a71c` | Confirmado · registro | Avisar de un cambio o actividad del componente `itunesstored.RentalAdded`. |
| `com.apple.language.changed` | `IntlPreferences` iOS 26.1 · `CF Darwin Post` `0x5f18`<br>`SpringBoard` iOS 26.1 · `CF Darwin AddObserver` `0x7e00`<br>`SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x8f20`<br>`IntlPreferences` iOS 27.2 · `CF Darwin Post` `0x20f6f5600`<br>`LaunchDaemons/com.apple.siriknowledged.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · publicación y registro y plist | Avisar de un cambio de idioma. |
| `com.apple.LaunchServices.ApplicationsChanged` | `LaunchDaemons/com.apple.accessibility.axassetsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio en las aplicaciones registradas. |
| `com.apple.LaunchServices.database` | `LaunchDaemons/com.apple.contactsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que la base de datos de LaunchServices cambió. |
| `com.apple.macbuddy.done` | `LaunchAgents/com.apple.ModelCatalogAgent.plist` iOS 27.2 · `notifyd.matching` | Confirmado · plist | Señalar que terminó el asistente de configuración correspondiente. |
| `com.apple.managedconfiguration.passcodechanged` | `UIKitCore` iOS 26.1 · `notify_register_dispatch` `0xd8f59c`<br>`UIKitCore` iOS 27.2 · `notify_register_dispatch` `0x1c43d0fa8` | Confirmado · registro | Avisar de un cambio del código del dispositivo. |
| `com.apple.ManagedConfiguration.profileListChanged` | `SystemConfiguration` iOS 26.1 · `notify_register_dispatch` `0x68468`<br>`configd_sim` iOS 27.2 · `notify_register_dispatch` `0x10002896c` | Confirmado · registro | Avisar de un cambio en la lista de perfiles de configuración. |
| `com.apple.MCX._managementStatusChangedForDomains` | `CoreFoundation` iOS 26.1 · `notify_post` `0x19cedc`<br>`CoreFoundation` iOS 27.2 · `CF Darwin PostWithOptions` `0x1c02f4a0c` | Confirmado · publicación | Avisar de cambios de gestión de dominios de preferencias. |
| `com.apple.minibuddy.done` | `LaunchAgents/com.apple.ModelCatalogAgent.plist` iOS 27.2 · `notifyd.matching` | Confirmado · plist | Señalar que terminó una etapa de configuración de MiniBuddy. |
| `com.apple.mobile.lockdown.device_name_changed` | `LaunchDaemons/com.apple.ind.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que cambió el nombre del dispositivo. |
| `com.apple.mobile.SubstantialTransition` | `AXSpringBoardServerInstance` iOS 26.1 · `CF Darwin AddObserver` `0x83dc`<br>`SpringBoard` iOS 26.1 · `CF Darwin Post` `0xb5864`<br>`AXSpringBoardServerInstance` iOS 27.2 · `CF Darwin AddObserver` `0x8250`<br>`SpringBoard` iOS 27.2 · `CF Darwin Post` `0xbd964` | Confirmado · publicación y registro | Señal interna de una transición sustancial del dispositivo. |
| `com.apple.mobilecal.timezonechanged` | `LaunchDaemons/com.apple.calaccessd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar del cambio de zona horaria a Calendar. |
| `com.apple.nano.watchlanguagechanged` | `IntlPreferences` iOS 26.1 · `CF Darwin Post` `0x17a4`<br>`IntlPreferences` iOS 27.2 · `CF Darwin Post` `0x20f6e5964` | Confirmado · publicación | Avisar de un cambio o actividad del componente `nano.watchlanguagechanged`. |
| `com.apple.nano.watchlocalechanged` | `IntlPreferences` iOS 26.1 · `CF Darwin Post` `0x1898`<br>`IntlPreferences` iOS 27.2 · `CF Darwin Post` `0x20f6e5a58` | Confirmado · publicación | Avisar de un cambio o actividad del componente `nano.watchlocalechanged`. |
| `com.apple.powerui.triggerlowruntimenotification` | `SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x7e09e8` | Confirmado · registro | Avisar de un cambio o actividad del componente `powerui.triggerlowruntimenotification`. |
| `com.apple.preferences.internal.searchSettingsChanged` | `Preferences` iOS 26.1 · `notify_register_dispatch` `0x66a70`<br>`Preferences` iOS 27.2 · `notify_register_dispatch` `0x1f4f28cbc` | Confirmado · registro | Avisar de un cambio o actividad del componente `preferences.internal.searchSettingsChanged`. |
| `com.apple.preferences.sounds.changed` | `SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0xaa6a4` | Confirmado · registro | Avisar de un cambio o actividad del componente `preferences.sounds.changed`. |
| `com.apple.private.restrict-post.HaywireAccessoryAttached` | `SpringBoard` iOS 26.1 · `CF Darwin AddObserver` `0x4ba38`<br>`SpringBoard` iOS 27.2 · `CF Darwin AddObserver` `0x4cfc8` | Confirmado · registro | Avisar de un cambio o actividad del componente `private.restrict-post.HaywireAccessoryAttached`. |
| `com.apple.purplebuddy.setupdone` | `LaunchDaemons/com.apple.navd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar que finalizó la configuración inicial. |
| `com.apple.purplebuddy.setupexited` | `LaunchDaemons/com.apple.parsecd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar que se salió del asistente de configuración. |
| `com.apple.runningboard.daemonstartup` | `RunningBoardServices` iOS 26.1 · `CF Darwin AddObserver` `0x37e24`<br>`RunningBoardServices` iOS 27.2 · `CF Darwin AddObserver` `0x1caf85c84` | Confirmado · registro | Avisar que arrancó el daemon de RunningBoard. |
| `com.apple.sharingd.daemon.started` | `SpringBoardUIServices` iOS 26.1 · `notify_register_dispatch` `0x4a9d8`<br>`SpringBoardUIServices` iOS 27.2 · `notify_register_dispatch` `0x1e2c128ec` | Confirmado · registro | Avisar de que arrancó sharingd. |
| `com.apple.sockpuppet.applications.updated` | `LaunchDaemons/com.apple.tccd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de actualizaciones en las apps complementarias de watchOS. |
| `com.apple.sysdiagnose.sysdiagnoseStarted` | `SpringBoard` iOS 26.1 · `notify_register_dispatch` `0x9224dc`<br>`SpringBoard` iOS 27.2 · `notify_register_dispatch` `0xac87e0` | Confirmado · registro | Avisar de un cambio o actividad del componente `sysdiagnose.sysdiagnoseStarted`. |
| `com.apple.system.clock_set` | `SpringBoardFoundation` iOS 26.1 · `notify_register_dispatch` `0x96110`<br>`SpringBoardFoundation` iOS 27.2 · `notify_register_dispatch` `0x1f09c1e44` | Confirmado · registro | Avisar de un ajuste del reloj del sistema. |
| `com.apple.system.timezone` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que cambió la zona horaria. |
| `com.apple.webclip.placeholder.added` | `UIKitCore` iOS 26.1 · `notify_post` `0x17bbf44`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c4e5342c` | Confirmado · publicación | Avisar de un cambio de estado de un acceso directo web (`placeholder.added`). |
| `com.apple.webclip.placeholder.removed` | `UIKitCore` iOS 26.1 · `notify_post` `0x17bca60`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c4e53f48` | Confirmado · publicación | Avisar de un cambio de estado de un acceso directo web (`placeholder.removed`). |
| `com.apple.webclip.placeholder.updated` | `UIKitCore` iOS 26.1 · `notify_post` `0x17bc604`<br>`UIKitCore` iOS 27.2 · `notify_post` `0x1c4e53aec` | Confirmado · publicación | Avisar de un cambio de estado de un acceso directo web (`placeholder.updated`). |
| `com.apple.webclip.uninstalled` | `WebKit` iOS 27.2 · `notify_register_dispatch` `0x1d966ea0c` | Confirmado · registro | Avisar de un cambio de estado de un acceso directo web (`uninstalled`). |
| `kCFLocaleCurrentLocaleDidChangeNotification` | `LaunchDaemons/com.apple.generativeexperiencesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en la configuración regional de Core Foundation. |
| `NSCurrentLocaleDidChangeNotification` | `LaunchDaemons/com.apple.generativeexperiencesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que cambió la configuración regional. |
| `SignificantTimeChangeNotification` | `LaunchDaemons/com.apple.sleepd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio significativo del reloj. |

## CoreLocation, CoreMotion, red, audio y accesorios

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.airportsettingsvisible` | `SpringBoard` iOS 26.1 · `notify_register_check` `0x861a0`<br>`SpringBoard` iOS 26.1 · `notify_post` `0x861c0`<br>`SpringBoard` iOS 27.2 · `notify_register_check` `0x879a0`<br>`SpringBoard` iOS 27.2 · `notify_post` `0x879c0` | Confirmado · publicación y registro | Comunicar la visibilidad de ajustes Wi‑Fi. |
| `com.apple.audio.aupbregistrarneeded` | `AudioToolboxCore` iOS 26.1 · `notify_register_dispatch` `0xaf3c8`<br>`AudioToolboxCore` iOS 26.1 · `notify_post` `0x1bdc58`<br>`AudioToolboxCore` iOS 27.2 · `notify_register_dispatch` `0x1de1e4094`<br>`AudioToolboxCore` iOS 27.2 · `notify_post` `0x1de2e88fc` | Confirmado · publicación y registro | Solicitar la intervención del registrador de Audio Units. |
| `com.apple.audio.listen-for-drc-changes` | `AudioToolbox` iOS 26.1 · `notify_register_dispatch` `0xbe1b8`<br>`AudioToolbox` iOS 27.2 · `notify_register_dispatch` `0x1e8141e5c` | Confirmado · registro | Señalar observación de cambios de compresión de rango dinámico. |
| `com.apple.bluetooth.AdaptiveJitterBufferChanged` | `CoreMotion` iOS 26.1 · `notify_register_dispatch` `0x1c9cb0`<br>`CoreMotion` iOS 27.2 · `notify_register_dispatch` `0x1e278caec` | Confirmado · registro | Avisar de cambios en el búfer adaptativo de audio Bluetooth. |
| `com.apple.bluetooth.power-changed` | `AccessibilityUtilities` iOS 26.1 · `CF Darwin Post` `0x4b020`<br>`AccessibilityUtilities` iOS 27.2 · `CF Darwin Post` `0x1c8a0d2c8` | Confirmado · publicación | Avisar de un cambio en la alimentación o activación de Bluetooth. |
| `com.apple.carkit.capabilities-changed` | `LaunchDaemons/com.apple.carkitd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en capacidades de CarPlay. |
| `com.apple.carkit.carplay-attached` | `LaunchDaemons/com.apple.carkitd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de una conexión de CarPlay. |
| `com.apple.CarrierCellularLogging.state` | `SpringBoardFoundation` iOS 26.1 · `CF Darwin AddObserver` `0x4bf0`<br>`SpringBoardFoundation` iOS 27.2 · `CF Darwin AddObserver` `0x1f08f9c30` | Confirmado · registro | Actualizar el estado del logging de telefonía móvil. |
| `com.apple.commcenter.DataSettingsChangedNotification` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en ajustes de datos móviles. |
| `com.apple.commcenter.QuickSwitchMode.changed` | `LaunchDaemons/com.apple.contactsd.plist` iOS 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de un cambio de modo de conmutación rápida de telefonía. |
| `com.apple.coreaudio.aqme_showgraph` | `AudioToolbox` iOS 26.1 · `notify_register_dispatch` `0xd7688`<br>`AudioToolbox` iOS 27.2 · `notify_register_dispatch` `0x1e81590fc` | Confirmado · registro | Activar el diagnóstico de Core Audio indicado por el nombre. |
| `com.apple.coreaudio.BorealisToggled` | `LaunchDaemons/com.apple.corespeechd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar que se alternó un modo interno de Core Audio. |
| `com.apple.coreaudio.centralstatedump` | `AudioToolboxCore` iOS 26.1 · `notify_register_dispatch` `0xa0de8`<br>`AudioToolboxCore` iOS 27.2 · `notify_register_dispatch` `0x1de1d8a34` | Confirmado · registro | Activar el diagnóstico de Core Audio indicado por el nombre. |
| `com.apple.coreaudio.components.changed` | `AudioToolboxCore` iOS 26.1 · `notify_post` `0x298abc`<br>`AudioToolboxCore` iOS 27.2 · `notify_post` `0x1de3b13c8`<br>`LaunchDaemons/com.apple.accessibility.axassetsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · publicación y plist | Avisar de cambios en los componentes de Core Audio. |
| `com.apple.coreaudio.list_components` | `AudioToolboxCore` iOS 26.1 · `notify_register_dispatch` `0x8157c`<br>`AudioToolboxCore` iOS 27.2 · `notify_register_dispatch` `0x1de1bc6c4` | Confirmado · registro | Activar el diagnóstico de Core Audio indicado por el nombre. |
| `com.apple.coreaudio.screensharingstate` | `AudioToolbox` iOS 26.1 · `notify_register_dispatch` `0xd77a4`<br>`AudioToolbox` iOS 27.2 · `notify_register_dispatch` `0x1e8159218` | Confirmado · registro | Avisar del estado de compartir pantalla para el subsistema de audio. |
| `com.apple.coreaudio.speechDetectionVAD.created` | `LaunchDaemons/com.apple.corespeechd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar la creación de un detector de actividad de voz. |
| `com.apple.CoreMotion.PocketState.queryStart` | `CoreMotion` iOS 26.1 · `CF Darwin Post` `0x2716d4`<br>`CoreMotion` iOS 27.2 · `CF Darwin Post` `0x1e2854b50` | Confirmado · publicación | Señalar el inicio de una consulta sobre detección de bolsillo. |
| `com.apple.CoreMotion.WakeGesturePreferencesChanged` | `CoreMotion` iOS 26.1 · `CF Darwin AddObserver` `0x1a635c`<br>`CoreMotion` iOS 27.2 · `CF Darwin AddObserver` `0x1e2767700` | Confirmado · registro | Posible cambio de preferencias del gesto de activación. |
| `com.apple.iapd.notify.extendedMode` | `SpringBoard` iOS 26.1 · `notify_register_check` `0xba6dc` | Confirmado · registro | Avisar de un cambio o actividad del componente `iapd.notify.extendedMode`. |
| `com.apple.locationd.appleAccountDidChange` | `locationd` iOS 26.1 · `notify_register_dispatch` `0x100d28cf8`<br>`locationd` iOS 27.2 · `notify_register_dispatch` `0x100e19678` | Confirmado · registro | Avisar a los consumidores de Core Location de un cambio de cuenta Apple. |
| `com.apple.locationd.appreset` | `UIKitCore` iOS 26.1 · `CF Darwin AddObserver` `0x18166d8`<br>`UIKitCore` iOS 27.2 · `CF Darwin AddObserver` `0x1c4eb1a40`<br>`LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · registro y plist | Señal interna de restablecimiento relacionado con una app y Core Location. |
| `com.apple.locationd.gathering.bufferedDevicesReceived` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que la recopilación recibió dispositivos almacenados. |
| `com.apple.locationd.gathering.came_up` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que arrancó el componente de recopilación de ubicación. |
| `com.apple.locationd.routine` | `CoreLocation` iOS 26.1 · `CF Darwin AddObserver` `0xe53c`<br>`CoreLocation` iOS 27.2 · `CF Darwin AddObserver` `0x1e2481b1c` | Confirmado · registro | Avisar de una actualización interna del componente de rutinas de locationd. |
| `com.apple.locationd.smoother` | `CoreLocation` iOS 26.1 · `CF Darwin AddObserver` `0x57514`<br>`CoreLocation` iOS 27.2 · `CF Darwin AddObserver` `0x1e24c7480` | Confirmado · registro | Avisar de una actualización interna del componente de suavizado de ubicación. |
| `com.apple.locationd.vehicle.connected` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que se conectó un vehículo. |
| `com.apple.locationd.vehicle.disconnected` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que se desconectó un vehículo. |
| `com.apple.locationd.vehicle.exit` | `LaunchDaemons/com.apple.routined.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de la salida del vehículo. |
| `com.apple.locationd.vehicular.changed.toVehicular` | `LaunchDaemons/com.apple.carkitd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de una transición a un estado vehicular. |
| `com.apple.locationd/Prefs` | `LaunchDaemons/com.apple.geod.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señalar cambios en preferencias de locationd. |
| `com.apple.nanoregistry.devicedidpair` | `LaunchDaemons/com.apple.ManagedSettingsAgent.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar del emparejamiento de un dispositivo complementario. |
| `com.apple.nanoregistry.devicedidunpair` | `LaunchDaemons/com.apple.mobiletimerd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar del desemparejamiento de un dispositivo complementario. |
| `com.apple.nanoregistry.watchdidbecomeactive` | `LaunchDaemons/com.apple.wcd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de que quedó activo un Apple Watch complementario. |
| `com.apple.networkConnect` | `SystemConfiguration` iOS 26.1 · `notify_register_check` `0x23c14`<br>`SystemConfiguration` iOS 26.1 · `notify_post` `0x27874`<br>`SystemConfiguration` iOS 27.2 · `notify_register_check` `0x1e54d2bec`<br>`SystemConfiguration` iOS 27.2 · `notify_post` `0x1e54d6860` | Confirmado · publicación y registro | Señal de conexión de red. |
| `com.apple.nsurlsessiond.started` | `CFNetwork` iOS 26.1 · `notify_register_dispatch` `0xa51b0`<br>`CFNetwork` iOS 27.2 · `notify_register_dispatch` `0x1cb5d3a24` | Confirmado · registro | Avisar de que arrancó nsurlsessiond. |
| `com.apple.system.config.network_change` | `CFNetwork` iOS 26.1 · `notify_register_check` `0x74410`<br>`configd_sim` iOS 26.1 · `notify_post` `0x100016adc`<br>`CFNetworkAgent` iOS 27.2 · `notify_register_check` `0x100006108`<br>`configd_sim` iOS 27.2 · `notify_post` `0x100016b50` | Confirmado · publicación y registro | Avisar de un cambio de configuración de red. |
| `com.apple.system.config.network_change.dns` | `configd_sim` iOS 26.1 · `notify_post` `0x100016930`<br>`configd_sim` iOS 27.2 · `notify_post` `0x1000169a4` | Confirmado · publicación | Avisar de cambios en la configuración DNS. |
| `com.apple.system.config.network_change.nwi` | `configd_sim` iOS 26.1 · `notify_post` `0x100016860`<br>`configd_sim` iOS 27.2 · `notify_post` `0x1000168d4` | Confirmado · publicación | Avisar de cambios en la información de red. |
| `com.apple.system.config.proxy_change` | `CFNetwork` iOS 26.1 · `notify_register_check` `0x74420`<br>`configd_sim` iOS 26.1 · `notify_post` `0x100016a00`<br>`CFNetworkAgent` iOS 27.2 · `notify_register_check` `0x100006118`<br>`configd_sim` iOS 27.2 · `notify_post` `0x100016a74` | Confirmado · publicación y registro | Avisar de cambios en la configuración de proxy. |
| `com.apple.system.SCNetworkConnectionOnDemand` | `SystemConfiguration` iOS 26.1 · `notify_register_check` `0x22f60`<br>`SystemConfiguration` iOS 27.2 · `notify_register_check` `0x1e54d1f64` | Confirmado · registro | Avisar de un cambio en la conexión de red bajo demanda. |
| `com.apple.CoreMotion.DeviceOrientation` | `CoreMotion` iOS 26.1 y iOS 27.2 | Probable | Posible señal de orientación de Core Motion. |

## Telefonía, multimedia y servicios de notificaciones

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.callhistory.notification.calls-changed` | `LaunchDaemons/com.apple.siriactionsd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en el historial de llamadas. |
| `com.apple.callkit.calldirectorymanager.identificationentrieschanged` | `LaunchDaemons/com.apple.facetimemessagestored.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Avisar de cambios en las entradas de identificación de llamadas. |
| `com.apple.mobileipod-prefsChanged` | `AudioToolbox` iOS 26.1 · `CF Darwin AddObserver` `0x1050e0`<br>`AudioToolbox` iOS 27.2 · `CF Darwin AddObserver` `0x1e817dba0` | Confirmado · registro | Avisar de un cambio o actividad del componente `mobileipod-prefsChanged`. |
| `com.apple.mobilemusicsettings.latenightmode` | `AudioToolbox` iOS 26.1 · `notify_register_dispatch` `0x4df3c`<br>`AudioToolbox` iOS 27.2 · `notify_register_dispatch` `0x1e80cc148` | Confirmado · registro | Avisar de un cambio o actividad del componente `mobilemusicsettings.latenightmode`. |
| `com.apple.telephonyutilities.callservicesd.fakeincomingmessage` | `LaunchDaemons/com.apple.telephonyutilities.callservicesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señal interna para un mensaje entrante simulado en callservicesd. |
| `com.apple.telephonyutilities.callservicesd.fakeoutgoingmessage` | `LaunchDaemons/com.apple.telephonyutilities.callservicesd.plist` iOS 26.1 y 27.2 · `notifyd.matching` | Confirmado · plist | Señal interna para un mensaje saliente simulado en callservicesd. |
| `com.apple.UserNotifications.Vendor.restart` | `UserNotificationsCore` iOS 27.2 · `notify_post` `0x20f89295c`<br>`UserNotificationsCore` iOS 27.2 · `notify_register_dispatch` `0x20f8b49e8` | Confirmado · publicación y registro | Señal de reinicio para el componente interno de notificaciones. |
| `com.apple.WebKit.mediaStreamingActivity` | `WebKit` iOS 27.2 · `notify_register_check` `0x1d8de7b4c`<br>`WebKit` iOS 27.2 · `notify_post` `0x1d8de7b98` | Confirmado · publicación y registro | Avisar de un cambio o actividad del componente `WebKit.mediaStreamingActivity`. |

## CoreDevice y Xcode (host)

| Notification ID | Origen (framework/binario/plist) | Nivel de confianza | Propósito probable |
| --- | --- | --- | --- |
| `com.apple.coredevice.dtuhidd.active` | `CoreSimulator → iPhoneOS/SimulatorHID` distribuido · `notify_register_dispatch` `0x9e10` | Confirmado · registro | Señalar que está activo el componente HID de CoreDevice. |
| `com.apple.coredevice.pasteboard.active` | `CoreSimulator → iPhoneOS/dtpasteboardd` distribuido · `notify_register_check` `0x100007d24`<br>`CoreSimulator → iPhoneOS/dtpasteboardd` distribuido · `notify_post` `0x100008350` | Confirmado · publicación y registro | Señalar que está activo el componente de portapapeles de CoreDevice. |
| `com.apple.dt.coredevice.triggerStateDump` | `CoreDeviceService` host · `notify_register_dispatch` `0x10000cb78` | Confirmado · host y registro | Solicitar un volcado de estado del host para diagnóstico de CoreDevice. |
| `com.apple.dt.Devices.DevicesMenu.terminate` | `DeviceKit` host · `notify_post` `0x778ee8` | Confirmado · host y publicación | Señalar la terminación del menú Dispositivos de Xcode. |
| `com.apple.dt.Devices.FLE.Failure` | `DevicesTrampoline` host · `notify_register_dispatch` `0x100001ee8` | Confirmado · host y registro | Señalar un fallo de inicialización de Devices. |
| `com.apple.dt.Devices.FLE.Success` | `DevicesTrampoline` host · `notify_register_dispatch` `0x100001ec4` | Confirmado · host y registro | Señalar que terminó correctamente la inicialización de Devices. |

## Comandos de reproducción

Ejecuta las consultas desde una terminal de macOS con acceso a CoreSimulator. En esta sesión, el sandbox rechazó algunas conexiones al servicio. Las consultas y la prueba desechable se repitieron con acceso al servicio.

### Detección, binarios del host y cruces manuales

```sh
dev=$(xcode-select -p)
xcode-select -p
xcodebuild -version
uname -m
xcrun simctl list runtimes -j
xcrun simctl list runtimes -j | jq -r '.runtimes[] | select(.platform == "iOS") | [.version,.buildversion,.runtimeRoot,.isAvailable,(.supportedArchitectures|join(","))] | @tsv'
xcrun simctl list devices booted
xcrun simctl help notify_post

sim=/Applications/Simulator.app/Contents/MacOS/Simulator
plutil -extract CFBundleShortVersionString raw /Applications/Simulator.app/Contents/Info.plist
plutil -extract CFBundleVersion raw /Applications/Simulator.app/Contents/Info.plist
otool -L "$sim" | rg 'SimulatorKit|CoreSimulator'
/usr/bin/strings -a "$sim" | rg 'com\.apple\.(UIKit\.Simulator|BiometricKit|iphonesimulator\.toggleincallstatusbar)' | sort -u

bridge=/Library/Developer/PrivateFrameworks/CoreSimulator.framework/Versions/A/Resources/Platforms/iphoneos/usr/libexec/CoreSimulatorBridge
r26=$(xcrun simctl list runtimes -j | jq -r '.runtimes[] | select(.platform == "iOS" and .version == "26.1") | .runtimeRoot')
r27=$(xcrun simctl list runtimes -j | jq -r '.runtimes[] | select(.platform == "iOS" and .version == "27.2") | .runtimeRoot')
biometric="$r26/System/Library/PrivateFrameworks/BiometricKit.framework/BiometricKit"
uikit="$r26/System/Library/PrivateFrameworks/UIKitCore.framework/UIKitCore"
xcrun llvm-objdump --macho --arch=arm64 --indirect-symbols "$uikit" |
  rg 'INDIRECT SYMBOL|notify_post|notify_register|CFNotificationCenterGetDarwin'
xcrun llvm-objdump --macho --disassemble --objc-meta-data "$sim" |
  rg -i -C 18 'literal pool for:.*(SimulatorShake|toggleincall|BiometricKit)|postDarwinNotification'
xcrun llvm-objdump --macho --disassemble "$sim" |
  rg -i '10003651c:|100036628:|10003515c:|1000351cc:|100036828:'
xcrun llvm-objdump --macho --arch=arm64 --disassemble "$biometric" |
  rg -i -C 9 'pearl\.match|fingerTouch\.match|oyster\.match|enrollmentChanged'
xcrun llvm-objdump --macho --disassemble "$bridge" |
  rg -i -C 6 'triggercloudsync|CoreSimulatorBridge.darwinNotifications|symbol stub.*notify_post'
nm -m /Library/Developer/PrivateFrameworks/CoreSimulator.framework/Versions/A/CoreSimulator |
  rg -i 'simulateMemoryWarning|DarwinNotification' | head -18

c="$r27/System/Library/Caches/com.apple.dyld/dyld_sim_shared_cache_arm64"
ls -lh "$c" "$c.01" "$c.map"
head -25 "$c.map"
rg -n -A 6 'UIKitCore.framework/UIKitCore$|BiometricKit[^/]*.framework/[^/]+$|SpringBoardServices.framework/SpringBoardServices$|libsystem_notify.dylib$' "$c.map"
rg -n 'NOTIFY_STATUS_SERVER_NOT_FOUND' "$dev/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator.sdk/usr/include/notify.h"
```

### Prueba de transporte con un nombre desechable

```sh
python3 - <<'PY'
import subprocess, uuid
for device in ("525543D4-E974-4CC0-89A0-4D147CA60A06", "B7A4C8F9-AF0B-461E-8FA0-BB793B0FBE2D"):
    name = "com.example.simulator.notify-probe." + uuid.uuid4().hex
    for args in (["spawn", device, "/usr/bin/notifyutil", "-p", name], ["notify_post", device, name]):
        try:
            p = subprocess.run(["xcrun", "simctl", *args], text=True, capture_output=True, timeout=10)
            print(args[:2], p.returncode, (p.stdout + p.stderr).strip())
        except subprocess.TimeoutExpired:
            print(args[:2], "timeout")
PY
```

### Extracción en Python

El bloque reúne las funciones ejecutadas durante la inspección. Selecciona el modo en la primera línea. `all_plists` recorre todos los plists y devuelve cada evento con su ruta y clave completas. `plists` usa `rg` para preseleccionar el literal de notifyd y aplica el filtro temático. `binary` lee Mach-O arm64 individuales, `cache` lee las imágenes del cache y `memory` busca cadenas relacionadas con memoria y temperatura a lo largo de sus regiones.

`binary` y `cache` resuelven literales inmediatos de llamadas ARM64 a stubs o símbolos exportados. Para CF comprueban la procedencia del puntero al centro Darwin. El análisis es local a la secuencia de instrucciones y puede omitir referencias indirectas, nombres construidos, registros tras saltos y variantes x86_64. `memory` atribuye regiones por proximidad al inicio de las imágenes del mapa, con menor certeza que `cache`. Si una versión futura mueve el cache o cambia el formato del mapa, ajusta `cache_path`.

<details>
<summary>Bloque reproducible de extracción</summary>

```sh
python3 - plists <<'PY'
import sys

from pathlib import Path
import json, os, plistlib, re, subprocess
from collections import Counter, defaultdict

def runtimes():
    data = json.loads(subprocess.check_output(["xcrun", "simctl", "list", "runtimes", "-j"]))
    return {r["version"]: Path(r["runtimeRoot"]) for r in data["runtimes"]
            if r.get("platform") == "iOS" and r.get("isAvailable")}

def walk_files(roots):
    for root in roots:
        for directory, subdirs, names in os.walk(root):
            subdirs.sort()
            for name in sorted(names):
                path = Path(directory) / name
                if not path.is_symlink():
                    yield path

apple_id = re.compile(rb"com\.apple\.[A-Za-z0-9_-]+(?:\.[A-Za-z0-9_-]+)*")

def plist_scan(roots, scan_all=False):
    rows, counts, examples = [], {}, []
    for version, root in roots.items():
        count = Counter()
        paths = [root / "System/Library" / name for name in
                 ("LaunchDaemons", "LaunchAgents", "PrivateFrameworks", "Frameworks")]
        if scan_all:
            files = walk_files(paths)
        else:
            matches = subprocess.run(["rg", "-a", "-l", "-0", "-g", "*.plist",
                                      r"com\.apple\.notifyd\.matching", *paths],
                                     capture_output=True, check=False).stdout
            files = (Path(os.fsdecode(value)) for value in matches.split(b"\x00") if value)
        for path in files:
            if path.suffix != ".plist":
                continue
            try:
                obj = plistlib.loads(path.read_bytes())
            except (ValueError, TypeError, OverflowError, OSError, plistlib.InvalidFileException):
                count["unparsed"] += 1
                continue
            count["parsed"] += 1
            def visit(node, keys=()):
                if isinstance(node, list):
                    for i, item in enumerate(node):
                        visit(item, (*keys, str(i)))
                elif isinstance(node, dict):
                    for key, value in node.items():
                        trail = (*keys, key)
                        if key == "com.apple.notifyd.matching":
                            count["matching dictionaries"] += 1
                            if len(examples) < 6:
                                examples.append([str(path.relative_to(root)), trail, value])
                        if "com.apple.notifyd.matching" in keys:
                            if key == "Notification" and isinstance(value, str):
                                rows.append([value, version, str(path.relative_to(root)), ".".join(trail)])
                        elif key == "Notification" and isinstance(value, str):
                            count["Notification outside notifyd matching"] += 1
                        visit(value, trail)
            visit(obj)
        counts[version] = count
    return {"rows": rows, "counts": counts, "examples": examples}

focus = re.compile(
    r"accessibility|voiceover|voice.over|assistivetouch|switchcontrol|speak.?screen|dynamic.?type|"
    r"(?:^|[.])(?:AX|UIkit|springboard|backboard|frontboard|runningboard|coresimulator|biometrickit|"
    r"iphonesimulator|coremotion|corelocation|locationd|cltm|mediaserverd|coreaudio)(?:[._-]|$)|"
    r"memorypressure|memorywarning|low.?memory|criticalmemory|jetsam|thermal|"
    r"battery|power.?source|lowpowermode|power.?mode|power.?state|capacity.?changed|"
    r"pluggedin|screensharing|display.?status|screen.?brightness|screen.?on|screen.?off|screen.?lock|"
    r"loginwindow|finishedboot|boot.?complete|first.?unlock|lockstate|device.?lock|"
    r"homebutton|sidebutton|carrier.?changed|airplane.?mode|orientation.?change|"
    r"locale.?changed|language.?changed|region.?changed|systemtime|clock.?change|time.?zone|"
    r"appinstalled|appuninstalled|applicationinstall|applicationuninstall|applicationstate|"
    r"locationservices|bluetooth.*(?:state|power)|wifi.*(?:state|power)|radio.?power|"
    r"faceid|touchid|biometric|simulator|CarPlay.*(?:status|change|connect)", re.I)
def compact_plists(data):
    selected = []
    for name, version, source, key in data["rows"]:
        if (focus.search(name) or extra.fullmatch(name)) and re.fullmatch(r"[A-Za-z0-9][A-Za-z0-9._/-]*", name):
            selected.append([name, version, source, key])
    data.update(rows=selected, matched_rows_before_filter=len(data["rows"]))
    return data

extra = re.compile(r"^(?:Apple(?:Date|Keyboards|Language|Number|PreferredContentSizeCategory|Time)(?:Preferences|Settings)?ChangedNotification|NSCurrentLocaleDidChangeNotification|kCFLocaleCurrentLocaleDidChangeNotification|SignificantTimeChangeNotification|com\.apple\.(?:LaunchServices\.(?:ApplicationsChanged|database)|LocalAuthentication\.ratchet\.StateDidChange|commcenter\.(?:DataSettingsChangedNotification|QuickSwitchMode\.changed)|carkit\.(?:capabilities-changed|carplay-attached)|locationd/Prefs|cloud\.quota\.simulate\.vfs\.(?:almostfull|notfull)|isp\.(?:backcamerapower|frontcamerapower)|coregraphics\.GUIConsoleSessionChanged|datamigrator\.migrationDidFinish|(?:purplebuddy\.setup(?:done|exited)|mini?buddy\.done|macbuddy\.done)|mobile\.lockdown\.device_name_changed|ProximityControl\.LockScreenDiscovery|DeviceAccess\.authorizationUpdated|callhistory\.notification\.calls-changed|callkit\.calldirectorymanager\.identificationentrieschanged|telephonyutilities\.callservicesd\.fake(?:incoming|outgoing)message|TextInput\.RemoveAllDynamicDictionariesNotification|(?:sockpuppet\.applications\.updated|nanoregistry\.(?:devicedidpair|devicedidunpair|watchdidbecomeactive))|livespeech\.localprefschanged|SynthesisProvider\.updatedVoices|voiceservices\.notification\.voice-update|appprotection\.change(?:\.hidden|\.locked)?|mobile\.keybagd\.lock_status))$")

import mmap, struct
from contextlib import contextmanager

APIS = re.compile(r"_(notify_(?:post(?:_.*)?|register_.*)|CFNotificationCenter(?:AddObserver|PostNotification(?:WithOptions)?|GetDarwinNotifyCenter))$")
NAMED = re.compile(rb"(?<=\x00)com\.apple\.[A-Za-z0-9_-]+(?:\.[A-Za-z0-9_-]+)*(?=\x00)")
SIGNALS = re.compile(r"simulatorshake|toggleincall|biometrickit|iphonesimulator|memorywarning|memorypressure|thermalpressure|therm(al|o).*chang|faceid|touchid|voiceover|accessibility|notif|changed|match|sleep|wake|lockstate|orientation", re.I)
SYSTEM = re.compile(r"UIKit|Biometric|SpringBoard|BackBoard|FrontBoard|RunningBoard|Accessibility|HID|GraphicsServices|CoreLocation|CoreMotion|CoreTelephony|CoreSimulator|SimulatorKit|DeviceHub|UserNotifications|Power|Thermal|Watchdog|MobileGestalt|notifyd|launchd|locationd|backboardd|runningboardd|powerd|thermalmonitord|mediaserverd|networkd|configd|symptomsd|CommCenter|MediaServices|CoreAudio|AudioToolbox|CoreBrightness|Preference|CFNetwork|CoreFoundation|SystemConfiguration|UserEventAgent|WebKit", re.I)

def unpack(fmt, data, off):
    return struct.unpack_from("<" + fmt, data, off)

def signed(value, bits):
    return (value ^ (1 << (bits - 1))) - (1 << (bits - 1))

def thin_offset(data):
    if data[:4] == b"\xcf\xfa\xed\xfe":
        return 0 if unpack("I", data, 4)[0] == 0x100000c else None
    if data[:4] not in (b"\xca\xfe\xba\xbe", b"\xca\xfe\xba\xbf"):
        return None
    wide = data[3] == 0xbf
    for i in range(struct.unpack_from(">I", data, 4)[0]):
        cpu, _, offset = struct.unpack_from(">II" + ("Q" if wide else "I"), data, 8 + i * (32 if wide else 20))
        if cpu == 0x100000c:
            return offset
    return None

def macho(data, base):
    sections, sym, indirect = [], None, None
    off = base + 32
    for _ in range(unpack("I", data, base + 16)[0]):
        cmd, size = unpack("II", data, off)
        if cmd == 0x19:
            for n in range(unpack("I", data, off + 64)[0]):
                name, segment, addr, count, offset, _, _, _, flags, first, stride, _ = unpack(
                    "16s16sQQ8I", data, off + 72 + 80 * n)
                sections.append((name.rstrip(b"\x00"), addr, count, base + offset, flags & 255, first, stride))
        elif cmd == 2:
            sym = unpack("4I", data, off + 8)
        elif cmd == 0xb:
            indirect = unpack("2I", data, off + 56)
        off += size
    stubs = {}
    if not sym or not indirect:
        return sections, stubs
    symoff, nsyms, stroff, _ = sym
    indirectoff, nindirect = indirect
    for _, addr, count, _, kind, first, stride in sections:
        if kind != 8 or not stride:
            continue
        for n in range(count // stride):
            if first + n >= nindirect:
                break
            index = unpack("I", data, base + indirectoff + 4 * (first + n))[0]
            if index >= nsyms:
                continue
            string = base + stroff + unpack("I", data, base + symoff + 16 * index)[0]
            name = data[string:data.find(b"\x00", string, string + 512)].decode("ascii", "replace")
            if APIS.fullmatch(name):
                stubs[addr + n * stride] = name
    return sections, stubs

def address_of(reg, data, start, pc, stubs, depth=80):
    delta = 0
    for distance in range(1, min(depth, (pc - start) // 4) + 1):
        offset = pc - 4 * distance
        word = unpack("I", data, offset)[0]
        addr, insn, dest = offset + address_of.vm_bias, word & 0xfc000000, word & 31
        if insn == 0x94000000:
            target = addr + (signed(word & 0x3ffffff, 26) << 2)
            if reg == 0 and stubs.get(target) == "_CFNotificationCenterGetDarwinNotifyCenter":
                return "Darwin"
            if reg < 19:
                return None
            continue
        if (insn == 0x14000000 or word & 0xff000010 == 0x54000000
                or word & 0x7c000000 == 0x34000000 or word & 0xfe000000 == 0xd6000000):
            return None
        if dest != reg:
            continue
        if word & 0xffe0ffe0 == 0xaa0003e0:
            reg = (word >> 16) & 31
        elif word & 0xff800000 == 0x91000000:
            delta += ((word >> 10) & 4095) << (12 if word & 0x400000 else 0)
            reg = (word >> 5) & 31
        elif word & 0x1f000000 == 0x10000000:
            immediate = signed((((word >> 5) & 0x7ffff) << 2) | ((word >> 29) & 3), 21)
            return (addr & ~4095) + (immediate << 12) + delta if word >> 31 else addr + immediate + delta
        elif word & 0x3b000000 == 0x39000000 and not word & 0x00400000:
            continue  # STR usa Rt como fuente.
        else:
            return None
    return None

def literal(data, sections, address, cf):
    if not isinstance(address, int):
        return None
    for name, vm, size, off, _, _, _ in sections:
        if not vm <= address < vm + size:
            continue
        loc = off + address - vm
        if cf and name == b"__cfstring" and loc + 32 <= len(data):
            pointer, length = unpack("QQ", data, loc + 16)
            for target in (pointer, pointer & ((1 << 36) - 1), pointer & ((1 << 43) - 1)):
                value = literal(data, sections, target, False)
                if value and len(value) == length:
                    return value
        if not cf and name in (b"__cstring", b"__const", b"__oslogstring"):
            end = data.find(b"\x00", loc, loc + 512)
            match = apple_id.fullmatch(data[loc:end]) if end >= 0 else None
            if match:
                return match[0].decode()
        break
    return None

def scan_binary(path, collect_strings):
    with path.open("rb") as f:
        if f.read(4) not in (b"\xcf\xfa\xed\xfe", b"\xca\xfe\xba\xbe", b"\xca\xfe\xba\xbf"):
            return None
        with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as data:
            base = thin_offset(data)
            if base is None:
                return None
            sections, stubs = macho(data, base)
            found, probable = [], set()
            for name, vm, size, off, _, _, _ in sections:
                if off + size > len(data):
                    continue
                if collect_strings and name in (b"__cstring", b"__ustring", b"__const"):
                    for match in NAMED.finditer(data, off, off + size):
                        value = match[0].decode()
                        if SIGNALS.search(value):
                            probable.add(value)
                if not stubs or name != b"__text":
                    continue
                address_of.vm_bias = vm - off
                code = data[off:off+size]
                for i, (word,) in enumerate(struct.iter_unpack("<I", code[:size & ~3])):
                    if word & 0x7c000000 != 0x14000000:
                        continue
                    pc = vm + 4 * i
                    api = stubs.get(pc + (signed(word & 0x3ffffff, 26) << 2))
                    if not api or "GetDarwin" in api:
                        continue
                    cf = api.startswith("_CF")
                    if cf and address_of(0, data, off, off + 4*i, stubs) != "Darwin":
                        continue
                    reg = 3 if "AddObserver" in api else int(cf)
                    value = literal(data, sections, address_of(reg, data, off, off + 4*i, stubs), cf)
                    if value:
                        found.append([value, api[1:], hex(pc)])
            return found, sorted(probable)

def binaries(roots):
    dev = Path(subprocess.check_output(["xcode-select", "-p"], text=True).strip())
    standalone = Path("/Applications/Simulator.app/Contents/MacOS")
    head = [standalone, dev / "Applications/Simulator.app/Contents/MacOS",
            dev.parent / "Applications/Simulator.app/Contents/MacOS",
            dev.parent / "Applications/DeviceHub.app/Contents/MacOS",
            dev.parent / "Applications/DeviceHub.app/Contents/Frameworks",
            dev.parent / "SharedFrameworks", dev / "Library/PrivateFrameworks",
            dev / "System/Library/PrivateFrameworks",
            dev / "Platforms/iPhoneSimulator.platform/Developer/Library/PrivateFrameworks",
            Path("/Library/Developer/PrivateFrameworks")]
    for path in walk_files(head):
        if (path.parent.name == "MacOS" or path.suffix == ".dylib"
                or any(p == path.name + ".framework" for p in path.parts)
                or (not path.suffix and path.stat().st_mode & 0o111)):
            yield "host", path, str(path), bool(re.search(r"Simulator|DeviceHub", str(path), re.I))
    for version, root in roots.items():
        folders = [root / "System/Library" / n for n in ("PrivateFrameworks", "Frameworks", "CoreServices")]
        folders += [root / n for n in ("usr/libexec", "usr/sbin", "usr/lib/system", "sbin")]
        for path in walk_files(folders):
            if not SYSTEM.search(path.name):
                continue
            if path.suffix == ".dylib" or not path.suffix and path.stat().st_mode & 0o111:
                yield version, path, str(path.relative_to(root)), path.name in {
                    "UIKitCore", "BiometricKit", "BiometricKit_Sim", "SpringBoard", "SpringBoardServices",
                    "BackBoardServices", "CoreLocation", "AccessibilityUtilities", "AXRuntime",
                    "FrontBoardServices", "RunningBoardServices", "GraphicsServices", "IOKit",
                    "CoreMotion", "UserNotifications", "CoreTelephony"}

def binary_scan(roots):
    confirmed, candidates, counts, images, errors = [], [], Counter(), [], []
    for version, path, label, strings in binaries(roots):
        try:
            result = scan_binary(path, strings)
        except (OSError, struct.error, ValueError) as exc:
            errors.append([label, str(exc)])
            continue
        if result is None:
            continue
        counts[version] += 1
        if strings:
            images.append([version, label])
        direct, heuristic = result
        confirmed.extend([value, version, label, api, pc] for value, api, pc in direct)
        candidates.extend([value, version, label] for value in heuristic)
    return dict(direct=confirmed, candidates=candidates, counts=counts, images=images, errors=errors)

from contextlib import ExitStack

class Cache:
    def __init__(self, path, stack):
        self.regions = []
        self.images = {}
        for item in sorted(path.parent.glob(path.name + "*")):
            if item != path and not re.fullmatch(r"\.\d+", item.name[len(path.name):]):
                continue
            fd = stack.enter_context(item.open("rb"))
            data = stack.enter_context(mmap.mmap(fd.fileno(), 0, access=mmap.ACCESS_READ))
            if not data[:16].startswith(b"dyld_v1"):
                continue
            mapoff, count = unpack("II", data, 16)
            for i in range(count):
                vm, size, off, _, _ = unpack("QQQII", data, mapoff + 32*i)
                self.regions.append((vm, vm + size, data, off))
        mapfile = path.with_suffix(".map")
        image_re = re.compile(r"^(/.+)\n\s+__TEXT (0x[0-9A-Fa-f]+) -> ", re.M)
        map_text = mapfile.read_text()
        self.images = {name: int(addr, 16) for name, addr in image_re.findall(map_text)}

    def locate(self, addr):
        for start, end, data, off in self.regions:
            if start <= addr < end:
                return data, off + addr - start
        raise ValueError("cache address " + hex(addr))

    def image(self, addr):
        data, base = self.locate(addr)
        sections, sym, indirect, linkedit = [], None, None, None
        off = base + 32
        for _ in range(unpack("I", data, base + 16)[0]):
            cmd, size = unpack("II", data, off)
            if cmd == 0x19:
                seg, vm, _, fileoff, _ = unpack("16s4Q", data, off + 8)
                if seg.rstrip(b"\x00") == b"__LINKEDIT":
                    linkedit = (vm, fileoff)
                for n in range(unpack("I", data, off + 64)[0]):
                    name, _, va, count, _, _, _, _, flags, first, stride, _ = unpack(
                        "16s16sQQ8I", data, off + 72 + 80*n)
                    sections.append((name.rstrip(b"\x00"), va, count, flags & 255, first, stride))
            elif cmd == 2:
                sym = unpack("4I", data, off + 8)
            elif cmd == 0xb:
                indirect = unpack("2I", data, off + 56)
            off += size
        return sections, sym, indirect, linkedit

    def symbols(self, sym, linkedit):
        symoff, nsyms, stroff, _ = sym
        linkvm, linkoff = linkedit
        data, syms = self.locate(linkvm + symoff - linkoff)
        names, strings = self.locate(linkvm + stroff - linkoff)
        def symbol(index):
            if index >= nsyms:
                return "", 0
            name, _, _, _, value = unpack("IBBHQ", data, syms + 16*index)
            p = strings + name
            return names[p:names.find(b"\x00", p, p + 512)].decode("ascii", "replace"), value
        return symbol

    def stubs(self, sections, sym, indirect, linkedit):
        if not (sym and indirect and linkedit and indirect[1]):
            return {}
        symbol = self.symbols(sym, linkedit)
        linkvm, linkoff = linkedit
        start, total = indirect
        data, off = self.locate(linkvm + start - linkoff)
        stubs = {}
        for _, va, count, kind, first, stride in sections:
            if kind != 8 or not stride:
                continue
            for i in range(min(count // stride, total - first)):
                index = unpack("I", data, off + 4*(first+i))[0]
                name, _ = symbol(index)
                if APIS.fullmatch(name):
                    stubs[va + i*stride] = name
        return stubs

    def exports(self):
        exports = {}
        for image in ("libsystem_notify.dylib", "CoreFoundation"):
            for name, addr in self.images.items():
                if Path(name).name != image:
                    continue
                _, sym, _, linkedit = self.image(addr)
                if not (sym and linkedit):
                    continue
                symbol = self.symbols(sym, linkedit)
                for i in range(sym[1]):
                    name, value = symbol(i)
                    if value and APIS.fullmatch(name):
                        exports[value] = name
        return exports

    def value(self, address, cf):
        if not isinstance(address, int):
            return None
        try:
            data, off = self.locate(address)
            if cf:
                pointer, length = unpack("QQ", data, off + 16)
                for target in (pointer, pointer & ((1 << 36)-1),
                               (pointer & 0xffffffff) + self.regions[0][0]):
                    value = self.value(target, False)
                    if value and len(value) == length:
                        return value
                return None
            end = data.find(b"\x00", off, off + 512)
            match = apple_id.fullmatch(data[off:end]) if end >= 0 else None
            return match[0].decode() if match else None
        except (ValueError, struct.error):
            return None

def cache_scan(path, version):
    with ExitStack() as stack:
        cache = Cache(path, stack)
        exports = cache.exports()
        rows, candidates, errors, images = [], [], [], []
        first_words = re.compile(rb"[\x14-\x17\x94-\x97]")
        for name, address in cache.images.items():
            if not SYSTEM.search(Path(name).name):
                continue
            try:
                sections, sym, indirect, linkedit = cache.image(address)
                stubs = cache.stubs(sections, sym, indirect, linkedit)
            except (ValueError, struct.error) as exc:
                errors.append([name, str(exc)])
                continue
            targets = dict(exports)
            targets.update(stubs)
            images.append([name, len(stubs)])
            for section, va, count, _, _, _ in sections:
                if section not in (b"__cstring", b"__text") or not count:
                    continue
                data, off = cache.locate(va)
                if section == b"__cstring":
                    for match in NAMED.finditer(data, off, off+count):
                        value = match[0].decode()
                        if SIGNALS.search(value):
                            candidates.append([value, version, name])
                    continue
                address_of.vm_bias = va - off
                for hit in first_words.finditer(data, off+3, off+count):
                    loc = hit.start()-3
                    if (loc-off) & 3:
                        continue
                    word = unpack("I", data, loc)[0]
                    pc = loc + address_of.vm_bias
                    api = targets.get(pc + (signed(word & 0x3ffffff, 26) << 2))
                    if not api or "GetDarwin" in api:
                        continue
                    cf = api.startswith("_CF")
                    if cf and address_of(0, data, off, loc, targets) != "Darwin":
                        continue
                    register = 3 if "AddObserver" in api else int(cf)
                    value = cache.value(address_of(register, data, off, loc, targets), cf)
                    if value:
                        rows.append([value, version, name, api[1:], hex(pc)])
        return dict(direct=rows, candidates=candidates, images=images, errors=errors, exports=exports)

rx = re.compile(rb"(?<![A-Za-z0-9._-])com\.apple\.[A-Za-z0-9._-]{0,65}(?:memorypressure|memorywarning|lowmemory|memory\.pressure|memory\.warning|memstatus|jetsam|thermalpressure)[A-Za-z0-9._-]{0,40}(?=\x00)", re.I)
def memory_strings(path):
    with ExitStack() as stack:
        cache = Cache(path, stack)
        images = sorted((va, name) for name, va in cache.images.items())
        import bisect
        starts = [x[0] for x in images]
        rows = defaultdict(set)
        for va, end, data, off in cache.regions:
            if va not in starts and not any(va <= n < end for n in starts):
                continue
            for match in rx.finditer(data, off, off+end-va):
                address = va + match.start() - off
                idx = bisect.bisect_right(starts, address) - 1
                if idx >= 0:
                    rows[match[0].decode()].add(images[idx][1])
        return {k: sorted(v) for k, v in rows.items()}

mode = sys.argv[1]
roots = runtimes()
if mode == "all_plists":
    output = plist_scan(roots, scan_all=True)
elif mode == "plists":
    output = compact_plists(plist_scan(roots))
elif mode == "binary":
    output = binary_scan(roots)
elif mode in ("cache", "memory"):
    output = {}
    for version, root in roots.items():
        cache_path = root / "System/Library/Caches/com.apple.dyld/dyld_sim_shared_cache_arm64"
        if cache_path.is_file() and cache_path.with_suffix(".map").is_file():
            output[version] = (cache_scan(cache_path, version) if mode == "cache"
                               else memory_strings(cache_path))
else:
    raise SystemExit("Usa all_plists, plists, binary, cache o memory")
print(json.dumps(output, default=str))
PY
```

</details>

