# OSINT4FUN - JOURNAL#2

Easy

## Challenge description

*Cette photo a été prise devant une boutique dont la maison mère a augmenté en 2026 le salaire de ses employés gagnant moins de 35 000€ brut.*

*De combien (en euros brut) est cette augmentation ?*

*Format de la réponse : 125* 

## Solution

Google Reverse Image is your best friend!

<p align="center">
  <img src="https://github.com/6jeanne6/CTF-Writeups/blob/main/2026/AdventOSINT4FUN/day_02/a8ed669aff072e8c2fe3235870f2ce93fbd3cee6c739444ba3690cf17222f29e.png" width="500"/>
</p>

A skyscraper, a traffic circle, streelights, tram catenary and a blue sign shop...

**Google Reverse Image** indicates this place is around `Place de Bretagne, in Nantes, France`.

On **Google Maps**, I search for a traffic circle not far from the road of a tram.

I found the location, behind is a telecommunications shop called Orange.

On **Google** I search for `Orange 2026 augmentation de salaire 35000`.

The preview of the website AEF info displays `une "mesure d'augmentation collective" de 400 euros bruts par an pour les salaires annuels de base inférieurs ou égaux à 35 000 euros`.

The flag is: `400`
