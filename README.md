# Hemligheten

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)

> **Arkiverat studentprojekt.** Spelet går inte längre att spela till fullo eftersom de fysiska ledtrådarna inte längre finns tillgängliga.

**Hemligheten** är ett hybridspel från kursen _Crossmedia: Projekt_ på Malmö universitet, vårterminen 2026. En digital berättelse kombineras med fysiska ledtrådar och låter spelaren kommunicera med Anna och Bodil för att avslöja en hemlighet.

[Öppna den digitala delen på GitHub Pages](https://siggebrandt.github.io/crossmedia/play/)

## Om spelet

Du spelar som journalist på MAUs skoltidning och får i uppdrag att undersöka en misstänkt historia kring Johannes. Berättelsen utvecklas genom konversationer med Anna och Bodil, medan den fysiska spelmiljön ger ledtrådar som låser upp nästa del av upplevelsen.

Spelet innehåller:

- Två interaktiva meddelandekonversationer
- Fyra kodlås kopplade till fysiska ledtrådar
- Ett avslutande moraliskt val
- Tre möjliga slut

```mermaid
flowchart LR
    A[Berättelsens start] --> B[Anna och Bodil]
    B --> C[Fysiska ledtrådar]
    C --> D[Fyra kodlås]
    D --> E[Avslutande val]
    E --> F[Tre möjliga slut]
```

## Upplägg

Under redovisningen följde spelaren berättelsens inledning och växlade mellan konversationerna med Anna och Bodil. Fysiska ledtrådar ledde till kodlås i den digitala upplevelsen, och efter att alla koder hittats kunde spelaren välja hur hemligheten skulle hanteras.

## Teknik

Projektet är byggt med HTML5, CSS och vanilla JavaScript. Det publiceras med GitHub Pages och använder inga externa paket eller ramverk.

## Projektgrupp

Grupp 4:

- **Kod:** Sigge Brandt och Markus Cehic
- **Manus:** Elvira Freiding, Hedda Karlfelt och Isak Marquina
