---
name: "VetCare — Sistema de Diseño"
description: "Sistema de diseño clínico minimalista en verde bosque, blanco y grises suaves para la gestión veterinaria moderna."
---

## Overview

**VetCare** es una plataforma de gestión veterinaria diseñada para clínicas modernas que buscan claridad, calma y precisión en su trabajo diario. La interfaz transmite confianza médica y serenidad mediante un enfoque **minimalista**: abundante espacio negativo, jerarquía tipográfica nítida y una paleta contenida dominada por blanco puro, grises neutros suaves y el verde bosque institucional (`#14532D`) reservado para acciones principales e identidad de marca.

## Colors

La paleta parte del color de marca **verde bosque** (`#14532D`), preservado de forma exacta para botones principales, indicadores de foco y el emblema de VetCare. Se combina con superficies blancas (`#FFFFFF`), fondos en gris muy suave (`#F6F8F7`) y grises neutros para textos y bordes sutiles, además de un tono rojo clínico (`#B91C1C`) exclusivo para estados de error de autenticación o validación.

```yaml
colors:
  verde-bosque: "#14532D"
  primary: "#14532D"
  on-primary: "#FFFFFF"
  primary-hover: "#12512C"
  primary-container: "#EAF3E8"
  on-primary-container: "#14532D"
  surface: "#F6F8F7"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F1F4F2"
  surface-container: "#E8ECEA"
  on-surface: "#161D17"
  on-surface-variant: "#586158"
  outline: "#717970"
  outline-variant: "#DCE5DA"
  error: "#B91C1C"
  on-error: "#FFFFFF"
  error-container: "#FFEDEA"
  on-error-container: "#690005"
```

## Typography

Se utiliza **Mulish** para títulos y encabezados de marca por su geometría amable y limpia, combinada con **Instrument Sans** para etiquetas, campos de formulario y texto funcional de alta legibilidad, y **Source Code Pro** para códigos o identificadores técnicos.

```yaml
typography:
  display-lg:
    fontFamily: "Mulish"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Mulish"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-sm:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

El sistema emplea una escala estricta basada en múltiplos de `4px` y `8px`. Las pantallas de autenticación utilizan un lienzo centrado con un contenedor principal acotado (`max-w-md`, ~420px–440px) y generoso margen exterior para preservar el equilibrio visual en escritorio y móvil.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

La profundidad se logra mediante contraste tonal suave entre el fondo gris claro (`surface`) y la tarjeta blanca (`surface-container-lowest`), apoyada por un borde sutil (`outline-variant`) y una sombra ambiental muy difusa y de baja opacidad. Se evitan sombras pesadas o efectos de desenfoque de vidrio.

## Shapes

Las formas combinan precisión clínica con cercanía: tarjetas principales con esquinas suavemente redondeadas (`16px`) e insumos y botones con radio medio (`8px`–`10px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 10px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Las transiciones son sobrias y rápidas, limitadas a cambios de color, opacidad y desplazamiento sutil en estados de foco, hover y aparición de mensajes de alerta.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

El tono de VetCare es **claro, cercano y profesional**, redactado en español neutro con mayúscula inicial de oración (`Sentence case`). Los botones usan verbos de acción directos ("Ingresar"), y los mensajes de error de autenticación explican con precisión qué ocurrió y cómo resolverlo sin culpar al usuario.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Alert** → `@components/alert.html` — `alert-info`, `alert-error`
- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-primary-disabled`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`, `input-field-password`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
