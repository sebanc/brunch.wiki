哪位大神帮我解决这个问题，使用的是恢复镜像是samus,装上后系统可以正常使用，但是Google play一直提示something went wrong,我参照一个帖子获取了相应的log,2020-12-27T12:29:10.055467+00:00 INFO kernel: [    1.388945] alt_syscall: table 'android' available.
2020-12-27T12:29:10.055469+00:00 INFO kernel: [    1.388968] alt_syscall: table 'android_permissive' available.
2020-12-27T12:30:09.493435+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(122)] run_oci PID: 2001
2020-12-27T12:30:47.224763+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(179)] Container PID: 2832
2020-12-27T12:30:50.001588+00:00 ERR arc-kmsg-logger[2827]: init: Could not start service 'vendor.hwcomposer-2-1' as part of class 'hal': File /vendor/bin/hw/android.hardware.graphics.composer@2.1-service-cheets(labeled "u:object_r:vendor_file:s0") has incorrect label or no domain transition from u:r:init:s0 to another SELinux domain defined. Have you configured your service correctly? https://source.android.com/security/selinux/device-policy#label_new_services_and_address_denials
2020-12-27T12:30:50.136269+00:00 ERR arc-kmsg-logger[2827]: android.hardware.health@2.0-impl: wakealarm_init: timerfd_create failed
2020-12-27T12:30:50.141381+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.health@1.0::IHealth/default
2020-12-27T12:30:50.532697+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.thermal@1.1::IThermal/default
2020-12-27T12:30:53.360070+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.graphics.composer@2.1::IComposer/default
2020-12-27T12:30:57.058459+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.audio@4.0::IDevicesFactory/default
2020-12-27T12:30:57.084797+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.audio@2.0::IDevicesFactory/msd
2020-12-27T12:30:57.111044+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.audio.effect@4.0::IEffectsFactory/default
2020-12-27T12:30:57.318753+00:00 ERR arc-kmsg-logger[2827]: init: Could not find service hosting interface android.hardware.audio.effect@4.0::IEffectsFactory/default
2020-12-27T12:52:41.612897+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(71)] Forcefully shutting down container 2832
2020-12-27T12:52:42.726610+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(273)] Cleaning up container 2832
2020-12-27T12:55:20.282128+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(122)] run_oci PID: 5395
2020-12-27T12:56:24.426538+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(179)] Container PID: 6240
2020-12-27T12:56:50.633852+00:00 ERR arc-kmsg-logger[6210]: init: Could not start service 'vendor.hwcomposer-2-1' as part of class 'hal': File /vendor/bin/hw/android.hardware.graphics.composer@2.1-service-cheets(labeled "u:object_r:vendor_file:s0") has incorrect label or no domain transition from u:r:init:s0 to another SELinux domain defined. Have you configured your service correctly? https://source.android.com/security/selinux/device-policy#label_new_services_and_address_denials
2020-12-27T12:56:51.217774+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.health@1.0::IHealth/default
2020-12-27T12:56:51.238264+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.thermal@1.1::IThermal/default
2020-12-27T12:56:51.437056+00:00 ERR arc-kmsg-logger[6210]: android.hardware.health@2.0-impl: wakealarm_init: timerfd_create failed
2020-12-27T12:56:54.535837+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.graphics.composer@2.1::IComposer/default
2020-12-27T12:56:58.744356+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.audio@4.0::IDevicesFactory/default
2020-12-27T12:56:58.788352+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.audio@2.0::IDevicesFactory/msd
2020-12-27T12:56:58.827818+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.audio.effect@4.0::IEffectsFactory/default
2020-12-27T12:56:59.223137+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.audio.effect@4.0::IEffectsFactory/default
2020-12-27T12:57:30.001045+00:00 INFO kernel: [ 2051.523359] ESDFS-fs (esdfs): mounted on top of /opt/google/containers/android/rootfs/android-data/data/media type ext4
2020-12-27T12:57:30.001081+00:00 INFO kernel: [ 2051.523796] ESDFS-fs (esdfs): mounted on top of /opt/google/containers/android/rootfs/android-data/data/media type ext4
2020-12-27T12:57:30.001088+00:00 INFO kernel: [ 2051.524135] ESDFS-fs (esdfs): mounted on top of /opt/google/containers/android/rootfs/android-data/data/media type ext4
2020-12-27T12:57:31.201937+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.usb.gadget@1.0::IUsbGadget/default
2020-12-27T12:57:31.383276+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.gatekeeper@1.0::IGatekeeper/default
2020-12-27T12:57:31.424475+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.health@2.0::IHealth/default
2020-12-27T12:57:31.470748+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.keymaster@4.0::IKeymasterDevice/default
2020-12-27T12:57:40.119366+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.camera.provider@2.4::ICameraProvider/external/0
2020-12-27T12:58:35.350132+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.power@1.0::IPower/default
2020-12-27T12:58:38.257289+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.light@2.0::ILight/default
2020-12-27T12:58:54.203519+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.soundtrigger@2.0::ISoundTriggerHw/default
2020-12-27T12:58:54.351309+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.health@2.0::IHealth/default
2020-12-27T12:59:33.936352+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.vibrator@1.0::IVibrator/default
2020-12-27T12:59:33.936817+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.vibrator@1.0::IVibrator/default
2020-12-27T12:59:33.988913+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.vibrator@1.0::IVibrator/default
2020-12-27T12:59:34.730877+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.ir@1.0::IConsumerIr/default
2020-12-27T12:59:44.820513+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.vr@1.0::IVr/default
2020-12-27T13:00:01.801468+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.oemlock@1.0::IOemLock/default
2020-12-27T13:00:23.054724+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.thermal@1.0::IThermal/default
2020-12-27T13:00:23.588125+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.contexthub@1.0::IContexthub/default
2020-12-27T13:00:28.080939+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.weaver@1.0::IWeaver/default
2020-12-27T13:00:28.081351+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.authsecret@1.0::IAuthSecret/default
2020-12-27T13:01:13.245882+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.gnss@1.1::IGnss/default
2020-12-27T13:01:13.275435+00:00 ERR arc-kmsg-logger[6210]: init: Could not find service hosting interface android.hardware.gnss@1.0::IGnss/default
2020-12-27T13:02:25.335106+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(250)] Gracefully shutting down container
2020-12-27T13:02:34.890593+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(86)] Killing container 6240
2020-12-27T13:02:37.362679+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(273)] Cleaning up container 6240
2020-12-27T13:02:40.502156+00:00 INFO kernel: [ 2362.028812] pkglist: removing com.android.providers.contacts
2020-12-27T13:02:40.507096+00:00 INFO kernel: [ 2362.033754] pkglist: removing com.android.bluetooth
2020-12-27T13:02:40.511085+00:00 INFO kernel: [ 2362.037740] pkglist: removing com.android.bluetoothmidiservice
2020-12-27T13:02:40.515075+00:00 INFO kernel: [ 2362.041734] pkglist: removing com.android.systemui
2020-12-27T13:02:40.521089+00:00 INFO kernel: [ 2362.047857] pkglist: removing com.android.location.fused
2020-12-27T13:02:40.528115+00:00 INFO kernel: [ 2362.054734] pkglist: removing com.android.providers.userdictionary
2020-12-27T13:02:40.544115+00:00 INFO kernel: [ 2362.070741] pkglist: removing com.android.wallpaperbackup
2020-12-27T13:02:40.553099+00:00 INFO kernel: [ 2362.079834] pkglist: removing com.android.shell
2020-12-27T13:02:40.559108+00:00 INFO kernel: [ 2362.085743] pkglist: removing com.android.vpndialogs
2020-12-27T13:02:40.579125+00:00 INFO kernel: [ 2362.105746] pkglist: removing com.android.cts.ctsshim
2020-12-27T13:02:40.595082+00:00 INFO kernel: [ 2362.121747] pkglist: removing com.google.android.apps.work.clouddpc.arc
2020-12-27T13:02:40.604084+00:00 INFO kernel: [ 2362.130751] pkglist: removing com.android.settings
2020-12-27T13:02:40.620086+00:00 INFO kernel: [ 2362.146717] pkglist: removing com.android.storagemanager
2020-12-27T13:02:40.636065+00:00 INFO kernel: [ 2362.162753] pkglist: removing android.autoinstalls.config.google.octopus
2020-12-27T13:02:40.652065+00:00 INFO kernel: [ 2362.178737] pkglist: removing com.android.managedprovisioning
2020-12-27T13:02:40.658087+00:00 INFO kernel: [ 2362.184758] pkglist: removing com.google.android.printservice.recommendation
2020-12-27T13:02:40.666081+00:00 INFO kernel: [ 2362.192750] pkglist: removing com.google.android.feedback
2020-12-27T13:02:40.674085+00:00 INFO kernel: [ 2362.200750] pkglist: removing com.android.proxyhandler
2020-12-27T13:02:40.682085+00:00 INFO kernel: [ 2362.208745] pkglist: removing com.google.android.tts
2020-12-27T13:02:40.690087+00:00 INFO kernel: [ 2362.216741] pkglist: removing com.google.android.gsf
2020-12-27T13:02:40.698083+00:00 INFO kernel: [ 2362.224740] pkglist: removing com.google.android.gms
2020-12-27T13:02:40.706085+00:00 INFO kernel: [ 2362.232748] pkglist: removing com.google.android.packageinstaller
2020-12-27T13:02:40.714083+00:00 INFO kernel: [ 2362.240740] pkglist: removing com.android.keychain
2020-12-27T13:02:40.722086+00:00 INFO kernel: [ 2362.248771] pkglist: removing com.google.android.syncadapters.contacts
2020-12-27T13:02:40.726103+00:00 INFO kernel: [ 2362.252804] pkglist: removing com.google.android.contacts
2020-12-27T13:02:40.733085+00:00 INFO kernel: [ 2362.259757] pkglist: removing com.android.onetimeinitializer
2020-12-27T13:02:40.745087+00:00 INFO kernel: [ 2362.271756] pkglist: removing com.google.android.webview
2020-12-27T13:02:40.757095+00:00 INFO kernel: [ 2362.283778] pkglist: removing com.android.musicfx
2020-12-27T13:02:40.763090+00:00 INFO kernel: [ 2362.289744] pkglist: removing com.google.android.apps.cloudprint
2020-12-27T13:02:40.783086+00:00 INFO kernel: [ 2362.309754] pkglist: removing com.android.se
2020-12-27T13:02:40.811094+00:00 INFO kernel: [ 2362.337742] pkglist: removing com.android.printspooler
2020-12-27T13:02:40.817064+00:00 INFO kernel: [ 2362.343738] pkglist: removing com.android.providers.settings
2020-12-27T13:02:40.825060+00:00 INFO kernel: [ 2362.351758] pkglist: removing com.android.systemui.theme.dark
2020-12-27T13:02:40.831119+00:00 INFO kernel: [ 2362.357745] pkglist: removing com.android.settings.intelligence
2020-12-27T13:02:40.839134+00:00 INFO kernel: [ 2362.365750] pkglist: removing com.android.statementservice
2020-12-27T13:02:40.843125+00:00 INFO kernel: [ 2362.369738] pkglist: removing com.google.android.deskclock
2020-12-27T13:02:40.850086+00:00 INFO kernel: [ 2362.376713] pkglist: removing com.android.backupconfirm
2020-12-27T13:02:40.859090+00:00 INFO kernel: [ 2362.385741] pkglist: removing android
2020-12-27T13:02:40.875088+00:00 INFO kernel: [ 2362.401744] pkglist: removing com.google.android.marvin.talkback
2020-12-27T13:02:40.884084+00:00 INFO kernel: [ 2362.410728] pkglist: removing com.android.certinstaller
2020-12-27T13:02:40.891082+00:00 INFO kernel: [ 2362.417753] pkglist: removing com.android.internal.display.cutout.emulation.wide
2020-12-27T13:02:40.899086+00:00 INFO kernel: [ 2362.425740] pkglist: removing com.android.internal.display.cutout.emulation.tall
2020-12-27T13:02:40.913081+00:00 INFO kernel: [ 2362.439733] pkglist: removing com.android.pacprocessor
2020-12-27T13:02:40.921060+00:00 INFO kernel: [ 2362.447753] pkglist: removing com.android.vending
2020-12-27T13:02:40.927084+00:00 INFO kernel: [ 2362.453733] pkglist: removing com.android.defcontainer
2020-12-27T13:02:40.943108+00:00 INFO kernel: [ 2362.469721] pkglist: removing com.android.providers.downloads
2020-12-27T13:02:40.951109+00:00 INFO kernel: [ 2362.477707] pkglist: removing com.android.companiondevicemanager
2020-12-27T13:02:40.960089+00:00 INFO kernel: [ 2362.486777] pkglist: removing com.android.htmlviewer
2020-12-27T13:02:40.968125+00:00 INFO kernel: [ 2362.494759] pkglist: removing com.android.externalstorage
2020-12-27T13:02:40.984125+00:00 INFO kernel: [ 2362.510745] pkglist: removing com.android.documentsui
2020-12-27T13:02:40.992142+00:00 INFO kernel: [ 2362.518776] pkglist: removing com.android.internal.display.cutout.emulation.narrow
2020-12-27T13:02:41.004144+00:00 INFO kernel: [ 2362.530830] pkglist: removing com.android.wallpapercropper
2020-12-27T13:02:41.012126+00:00 INFO kernel: [ 2362.538757] pkglist: removing com.google.android.ext.shared
2020-12-27T13:02:41.020108+00:00 INFO kernel: [ 2362.546749] pkglist: removing com.android.providers.media
2020-12-27T13:02:41.026061+00:00 INFO kernel: [ 2362.552738] pkglist: removing com.android.providers.calendar
2020-12-27T13:02:41.030069+00:00 INFO kernel: [ 2362.556744] pkglist: removing com.android.providers.telephony
2020-12-27T13:02:41.034065+00:00 INFO kernel: [ 2362.560801] pkglist: removing com.google.android.ext.services
2020-12-27T13:02:41.039076+00:00 INFO kernel: [ 2362.565960] pkglist: removing com.android.cts.priv.ctsshim
2020-12-27T13:02:50.279331+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(122)] run_oci PID: 7781
2020-12-27T13:03:30.111092+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(179)] Container PID: 8001
2020-12-27T13:03:36.056087+00:00 ERR arc-kmsg-logger[7975]: init: Could not start service 'vendor.hwcomposer-2-1' as part of class 'hal': File /vendor/bin/hw/android.hardware.graphics.composer@2.1-service-cheets(labeled "u:object_r:vendor_file:s0") has incorrect label or no domain transition from u:r:init:s0 to another SELinux domain defined. Have you configured your service correctly? https://source.android.com/security/selinux/device-policy#label_new_services_and_address_denials
2020-12-27T13:03:36.597469+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.health@1.0::IHealth/default
2020-12-27T13:03:36.612098+00:00 ERR arc-kmsg-logger[7975]: android.hardware.health@2.0-impl: wakealarm_init: timerfd_create failed
2020-12-27T13:03:36.647544+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.thermal@1.1::IThermal/default
2020-12-27T13:03:38.975201+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.graphics.composer@2.1::IComposer/default
2020-12-27T13:03:49.018267+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.audio@4.0::IDevicesFactory/default
2020-12-27T13:03:49.036757+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.audio@2.0::IDevicesFactory/msd
2020-12-27T13:03:49.122536+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.audio.effect@4.0::IEffectsFactory/default
2020-12-27T13:03:49.485692+00:00 ERR arc-kmsg-logger[7975]: init: Could not find service hosting interface android.hardware.audio.effect@4.0::IEffectsFactory/default
2020-12-27T13:03:59.659051+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(250)] Gracefully shutting down container
2020-12-27T13:04:03.985070+00:00 INFO kernel: [ 2445.511994] ESDFS-fs (esdfs): mounted on top of /opt/google/containers/android/rootfs/android-data/data/media type ext4
2020-12-27T13:04:03.985113+00:00 INFO kernel: [ 2445.512595] ESDFS-fs (esdfs): mounted on top of /opt/google/containers/android/rootfs/android-data/data/media type ext4
2020-12-27T13:04:03.986062+00:00 INFO kernel: [ 2445.513401] ESDFS-fs (esdfs): mounted on top of /opt/google/containers/android/rootfs/android-data/data/media type ext4
2020-12-27T13:04:06.342064+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(86)] Killing container 8001
2020-12-27T13:04:06.369827+00:00 INFO session_manager[1572]: [INFO:android_oci_wrapper.cc(273)] Cleaning up container 8001



