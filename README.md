<div align="center">

# 🪟 Windows 11 Unattended + Ventoy

**Instalación desatendida, limpia y optimizada de Windows 11 Pro (`es-MX`) usando Ventoy.**

[![Windows 11](https://img.shields.io/badge/Windows%2011-Pro%20x64-0078D6?style=for-the-badge&logo=windows11&logoColor=white)](https://www.microsoft.com/es-mx/software-download/windows11)
[![Ventoy](https://img.shields.io/badge/Ventoy-Auto%20Install-2EA44F?style=for-the-badge&logo=usb&logoColor=white)](https://www.ventoy.net/)
[![Idioma](https://img.shields.io/badge/Idioma-es--MX-orange?style=for-the-badge)](https://learn.microsoft.com/windows-hardware/manufacture/desktop/default-input-locales-for-windows-language-packs)
[![Sin Bloatware](https://img.shields.io/badge/Bloatware-Eliminado-red?style=for-the-badge)](#limpieza-de-bloatware-al-primer-inicio)

</div>

---

## 📋 Descripción

Este repositorio contiene el archivo de respuesta [`autounattend.xml`](./autounattend.xml) y la configuración [`ventoy.json`](./ventoy.json) para automatizar la instalación de **Windows 11 Pro (x64)** en español (México / Latinoamérica) mediante el plugin **Auto Installation** de [Ventoy](https://www.ventoy.net/en/plugin_autoinstall.html).

El objetivo es obtener una instalación **rápida, privada, sin cuenta Microsoft obligatoria y libre de bloatware**, lista para usarse desde el primer inicio de sesión.

> [!IMPORTANT]
> Este repositorio **no incluye la imagen `.iso` de Windows 11**. Debes descargar tu propia ISO oficial desde [Microsoft](https://www.microsoft.com/es-mx/software-download/windows11) o [UUP dump](https://uupdump.net/) y copiarla a tu USB con Ventoy.

---

## ✨ ¿Qué incluye esta configuración?

### 🛠️ Bypass de requisitos de hardware (`windowsPE`)
Permite instalar Windows 11 en equipos que no cumplen con las restricciones de hardware oficiales:
- ✅ Omite la comprobación de **TPM 2.0** (`BypassTPMCheck`)
- ✅ Omite la comprobación de **Secure Boot** (`BypassSecureBootCheck`)
- ✅ Omite la comprobación mínima de **RAM** (`BypassRAMCheck`)
- ✅ Acepta automáticamente el acuerdo de licencia (EULA)
- ✅ Selecciona automáticamente **Windows 11 Pro** mediante la clave genérica oficial de instalación

### 🔒 Privacidad, IA y telemetría (`specialize`)
| Ajuste | Registro / Política | Efecto |
| :--- | :--- | :--- |
| **Instalación sin internet** | `OOBE\BypassNRO = 1` | Permite omitir la conexión obligatoria y cuenta Microsoft |
| **Sin telemetría** | `DataCollection\AllowTelemetry = 0` | Desactiva el envío de datos de diagnóstico |
| **Sin Copilot** | `WindowsCopilot\TurnOffWindowsCopilot = 1` | Deshabilita Windows Copilot |
| **Sin análisis de IA** | `WindowsAI\DisableAIDataAnalysis = 1` | Deshabilita funciones de análisis de datos con IA / Recall |
| **Sin Widgets ni Noticias** | `Dsh\AllowNewsAndInterests = 0` | Oculta el panel de Widgets y noticias |
| **Sin apps patrocinadas** | `CloudContent\DisableWindowsConsumerFeatures = 1` | Evita la descarga automática de apps promocionales |
| **Sin sugerencias web** | `Explorer\DisableSearchBoxSuggestions = 1` | Desactiva sugerencias web en el buscador de Windows |

### 👤 OOBE y cuenta local (`oobeSystem`)
- **Idioma y región:** Español (México) `es-MX` — Teclado Latinoamérica (`080a:0000080a`)
- **Asistente OOBE omitido:** Oculta las pantallas de EULA, registro OEM, cuenta online, configuración de Wi-Fi y preguntas de privacidad (`ProtectYourPC = 3`)
- **Cuenta local creada automáticamente:**
  - **Usuario:** `Admin`
  - **Grupo:** `Administrators`
  - **Contraseña:** *(vacía por defecto)*

> [!WARNING]
> Por seguridad, recuerda **asignar una contraseña** a la cuenta `Admin` inmediatamente después de finalizar la instalación (o edita el usuario/contraseña en `autounattend.xml` antes de instalar).

### 🧹 Limpieza de bloatware al primer inicio
Al iniciar sesión por primera vez, se ejecuta un script de PowerShell que desinstala tanto los paquetes instalados como los paquetes aprovisionados (*Provisioned Packages*) de las siguientes aplicaciones:

`Copilot` · `BingNews` · `BingWeather` · `Clipchamp` · `Solitaire` · `Teams` · `Xbox` · `Zune` · `Todos` · `GetHelp` · `Getstarted` · `FeedbackHub` · `People` · `YourPhone` · `PowerAutomate` · `OneNote` · `OfficeHub`

---

## 📁 Estructura de carpetas en tu USB con Ventoy

Para que Ventoy reconozca automáticamente el archivo `autounattend.xml`, organiza la partición principal de tu memoria USB exactamente así:

```text
USB_VENTOY/
├── OS/
│   └── Windows11_Client_x64_es-mx_26300_9457.iso   # Tu imagen ISO de Windows 11
└── ventoy/
    ├── ventoy.json                                  # Configuración del plugin Auto Install
    └── autounattend.xml                             # Archivo de respuesta desatendida
```

---

## 🚀 Cómo usarlo paso a paso

### 1. Prepara tu USB con Ventoy
Descarga e instala [Ventoy](https://www.ventoy.net/en/download.html) en tu memoria USB.

### 2. Copia la imagen ISO
Crea la carpeta `OS` en la raíz de tu USB y copia ahí tu imagen ISO de Windows 11.

### 3. Copia los archivos de este repositorio
Crea la carpeta `ventoy` en la raíz de tu USB (en minúsculas) y copia dentro los archivos [`ventoy.json`](./ventoy.json) y [`autounattend.xml`](./autounattend.xml).

### 4. Verifica el nombre de tu ISO en `ventoy.json`
Abre `/ventoy/ventoy.json` y asegúrate de que el campo `"image"` coincida **exactamente** (incluyendo mayúsculas y minúsculas) con la ruta y el nombre de tu archivo `.iso`:

```json
{
    "auto_install": [
        {
            "image": "/OS/Windows11_Client_x64_es-mx_26300_9457.iso",
            "template": "/ventoy/autounattend.xml"
        }
    ]
}
```

### 5. Arranca desde la USB e instala
1. Inicia tu PC desde la USB con Ventoy.
2. Selecciona la ISO de Windows 11 en el menú de Ventoy.
3. Elige **Boot in normal mode**.
4. Ventoy te mostrará un menú preguntando con qué plantilla iniciar: selecciona **`/ventoy/autounattend.xml`**.
5. Selecciona el disco/partición donde deseas instalar Windows *(el particionado sigue siendo manual para evitar borrar discos por accidente)* y deja que el instalador termine automáticamente.

---

## ⚙️ Personalización

Puedes abrir [`autounattend.xml`](./autounattend.xml) con cualquier editor de texto y ajustar fácilmente:

- **Nombre de usuario o contraseña:** busca la etiqueta `<LocalAccount>` y cambia `<Name>Admin</Name>` o agrega una contraseña en `<Value></Value>`.
- **Idioma o distribución de teclado:** modifica los valores `es-MX` y `080a:0000080a` en las secciones `Microsoft-Windows-International-Core-WinPE` y `Microsoft-Windows-International-Core`.
- **Conservar alguna app (por ejemplo, Xbox o OneNote):** elimina su entrada de la lista `$apps=@(...)` dentro de `<FirstLogonCommands>`.
- **Edición de Windows:** la clave incluida (`VK7JG-NPHTM-C97JM-9MPGT-3V66T`) es una **clave genérica pública de Microsoft** que solo sirve para seleccionar la edición *Windows 11 Pro* durante la instalación; **no activa Windows**. Posteriormente debes activar el sistema con tu propia licencia legítima.

---

## 📝 Notas

- **Particionado seguro:** Este archivo `autounattend.xml` **no formatea discos automáticamente**, permitiéndote elegir manualmente en qué unidad instalar Windows 11.
- **Compatibilidad:** Probado con **Windows 11 x64 (`es-MX`)** y **Ventoy**.
