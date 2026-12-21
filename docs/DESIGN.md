---
version: alpha
name: App Universitaria UDLA
description: clara, guiada y rápida para estudiantes en movimiento
colors:
  primary: "#8f0000"
  on-primary: "#ffffff"
  surface: "#ffffff"
  surface-alt: "#f6f1f1"
  on-surface: "#222222"
  on-surface-muted: "#555555"
  line: "#cccccc"
  success: "#2e7d32"
  error: "#c62828"
  focus: "#1565c0"
  frame: "#222222"
  backdrop: "#e6e6e6"
typography:
  title:
    fontFamily: Arial
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
  body:
    fontFamily: Arial
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: Arial
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.3
rounded:
  sm: 4px
  md: 8px
  frame: 44px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  touch-target: 44px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 48px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: 16px
  phone-frame:
    backgroundColor: "{colors.backdrop}"
    borderColor: "{colors.frame}"
    rounded: "{rounded.frame}"
    width: 390px
    height: 844px
    border: 12px
---

# DESIGN.md

## Overview

Interfaz móvil pensada para estudiantes UDLA que necesitan resolver deberes, notas, ubicación de aulas, bus y trámites sin saturación visual.

## Colors

`primary` (#8f0000) para acciones principales y marca UDLA; `surface`/`surface-alt` para tarjetas y fondos; `error` para alertas/conflictos (con texto o ícono).

## Typography

Tipografía base de respaldo Arial (o la exportada desde Figma) con jerarquía clara y lectura fácil.

## Layout

Celular primero (390 px de ancho), una columna.

**Vista:** `celular`.

## Components

Tarjetas con `padding: 16px`, botones principales de 48 px de alto, barra inferior de navegación y estados visibles de error/confirmación.

## Do's and Don'ts

- Sí: una acción primaria dominante por tarjeta o vista.
- Sí: objetivos táctiles de 44 px o más y letra de 16 px o más.
- No: comunicar algo solo con color (agregar texto o ícono).
- Sí: ofrecer entrada dual (QR y código de 6 dígitos) cuando falle la cámara.
