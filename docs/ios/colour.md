---
layout: layouts/docs.njk
title: Colour
colourGroups:
  - heading: Semantic
    description: Use these colours in the context they’re designed for. In all ohter cases, use a named colour from the colour palette instead.
    colours:
      - token: nhsBackground
        light: "#f0f4f5"
        dark: "#1b2429"
      - token: nhsText
        light: "#212b32"
        dark: "#ffffff"
      - token: nhsSecondaryText
        light: "#4c6272"
        dark: "#c8d3d9"
      - token: nhsBorder
        light: "#ccdff0"
        dark: "#4c6272"
      - token: nhsChevron
        light: "#80afdf"
        dark: "#4787c2"
  - heading: Accent
    description: This can be used as an accent colour, and represents the NHS brand blue.
    colours:
      - token: nhsAccent
        light: "#005eb8"
        dark: "#52a0ff"
  - heading: Core palette
    colours:
      - token: nhsBlue
        light: "#005eb8"
        dark: "#52a0ff"
      - token: nhsAquaGreen
        light: "#00a499"
        dark: "#58bbb2"
      - token: nhsBlack
        light: "#212b32"
        dark: "#ffffff"
      - token: nhsGreen
        light: "#007f3b"
        dark: "#00c55f"
      - token: nhsOrange
        light: "#ed8b00"
        dark: "#ffa240"
      - token: nhsPink
        light: "#ae2573"
        dark: "#f681ba"
      - token: nhsPurple
        light: "#5c338e"
        dark: "#a988dd"
      - token: nhsRed
        light: "#d5281b"
        dark: "#f76957"
      - token: nhsWhite
        light: "#ffffff"
        dark: "#263037"
      - token: nhsWarmYellow
        light: "#ffb81c"
      - token: nhsYellow
        light: "#ffeb3b"
        dark: "#ffffff"
  - heading: Greyscale
    colours:
      - token: nhsGrey1
        light: "#4c6272"
        dark: "#c8d3d9"
      - token: nhsGrey2
        light: "#768692"
        dark: "#aab5bc"
      - token: nhsGrey3
        light: "#aeb7bd"
        dark: "#7b888f"
      - token: nhsGrey4
        light: "#d8dde0"
        dark: "#4c5a63"
      - token: nhsGrey5
        light: "#f0f4f5"
        dark: "#1b2429"
  - heading: Dark variants
    colours:
      - token: nhsDarkAquaGreen
        light: "#004a45"
        dark: "#bae6e3"
      - token: nhsDarkBlue
        light: "#003087"
        dark: "#ccdff1"
      - token: nhsDarkGreen
        light: "#004c23"
        dark: "#cce5d8"
      - token: nhsDarkOrange
        light: "#5f3800"
        dark: "#fbe8cc"
      - token: nhsDarkPink
        light: "#6e234b"
        dark: "#efd3e3"
      - token: nhsDarkPurple
        light: "#330072"
        dark: "#ded6e8"
      - token: nhsDarkRed
        light: "#801810"
        dark: "#f7d4d1"
      - token: nhsDarkWarmYellow
        light: "#664a0b"
        dark: "#fff1d2"
      - token: nhsDarkYellow
        light: "#595215"
        dark: "#fff9c4"
  - heading: Pale variants
    colours:
      - token: nhsPaleAquaGreen
        light: "#bae6e3"
        dark: "#004a45"
      - token: nhsPaleBlue
        light: "#ccdff1"
        dark: "#003087"
      - token: nhsPaleGreen
        light: "#cce5d8"
        dark: "#004c23"
      - token: nhsPaleOrange
        light: "#fbe8cc"
        dark: "#5f3800"
      - token: nhsPalePink
        light: "#efd3e3"
        dark: "#6e234b"
      - token: nhsPalePurple
        light: "#ded6e8"
        dark: "#330072"
      - token: nhsPaleRed
        light: "#f7d4d1"
        dark: "#801810"
      - token: nhsPaleWarmYellow
        light: "#fff1d2"
        dark: "#664a0b"
      - token: nhsPaleYellow
        light: "#fff9c4"
        dark: "#595215"
  - heading: Fixed colours
    description: These use the same colour value in both light and dark mode. Use them when you need a colour that does not change.
    colours:
      - token: nhsBlueOnly
        light: "#005eb8"
      - token: nhsAquaGreenOnly
        light: "#00a499"
      - token: nhsBlackOnly
        light: "#212b32"
      - token: nhsGreenOnly
        light: "#007f3b"
      - token: nhsOrangeOnly
        light: "#ed8b00"
      - token: nhsPinkOnly
        light: "#ae2573"
      - token: nhsPurpleOnly
        light: "#5c338e"
      - token: nhsRedOnly
        light: "#d5281b"
      - token: nhsWhiteOnly
        light: "#ffffff"
      - token: nhsDarkAquaGreenOnly
        light: "#004a45"
      - token: nhsDarkBlueOnly
        light: "#003087"
      - token: nhsDarkGreenOnly
        light: "#004c23"
      - token: nhsDarkOrangeOnly
        light: "#5f3800"
      - token: nhsDarkPinkOnly
        light: "#6e234b"
      - token: nhsDarkPurpleOnly
        light: "#330072"
      - token: nhsDarkRedOnly
        light: "#801810"
      - token: nhsDarkYellowOnly
        light: "#595215"
      - token: nhsPaleAquaGreenOnly
        light: "#bae6e3"
      - token: nhsPaleBlueOnly
        light: "#ccdff1"
      - token: nhsPaleGreenOnly
        light: "#cce5d8"
      - token: nhsPaleOrangeOnly
        light: "#fbe8cc"
      - token: nhsPalePinkOnly
        light: "#efd3e3"
      - token: nhsPalePurpleOnly
        light: "#ded6e8"
      - token: nhsPaleRedOnly
        light: "#f7d4d1"
      - token: nhsPaleYellowOnly
        light: "#fff9c4"
section: iOS
subsection: Styles
theme: Styles
---

Colours are defined in the NHS iOS App Design as extensions on SwiftUI's `Color`.

All colours will adapt to dark mode, except for those with the 'Only' suffix, which are fixed.

{% for group in colourGroups %}

## {{ group.heading }}

{% if group.description %}<p>{{ group.description }}</p>{% endif %}

<table class="app-table--no-border">
  <thead>
    <tr>
      <th>Code</th>
      <th>Light</th>
      <th>Dark</th>
    </tr>
  </thead>
  <tbody>
    {%- for colour in group.colours %}
    <tr>
      <th class="nhsuk-u-width-full">
        <code class="nhsuk-u-font-weight-normal">.{{ colour.token }}</code>
      </th>
      <td class="nhsuk-u-padding-0">
        <span class="app-colour-list__swatch {{ "app-colour-list__swatch--bordered" if colour.token == "nhsGrey5" or colour.token == "nhsBackground" }}" style="background-color:{{ colour.light }}"></span>
      </td>
      <td class="nhsuk-u-padding-0">
        <span class="app-colour-list__swatch" style="background-color:{{ colour.dark if colour.dark else colour.light }}"></span>
      </td>
    </tr>
    {%- endfor %}
  </tbody>
</table>

{% endfor %}
