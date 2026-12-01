# OSINT4FUN - JOURNAL#1

Easy

## Challenge description

*7 novembre 2026, 6h45 Noël en métropole c'est chouette mais un peu sombre et froid.*
*Allez je quitte l'hôtel et c'est parti pour quelques heures d'avion avant de profiter de la mer et du soleil !*

*Quel est le numéro du vol que je vais prendre ?*

*Format de la réponse : XF1234*

## Solution

The blog post gives us:
- a date and hour: `7 novembre 2026, 6h45`
- a photo
It asks for the number of the flight the person will take.

<p align="center">
  <img src="https://github.com/6jeanne6/CTF-Writeups/blob/main/2026/AdventOSINT4FUN/day_01/1e3139f706347f4be6a46f8e92ad37ed5d29341f1ba24b7e6cab230bc2318442.jpg" width="500"/>
</p>

Google Lens indicates that the picture displays CFA Franc banknotes, used mainly in West and Central Africa, and a medicine to treat malaria.

You can use tools such as [Flightera](https://www.flightera.net/en/search) to track down past flights.

Thus, I search for `Nantes Atlantique (NTE)` as departure place the 7th of November 2026 after 7AM.

Amont the flights displayed, there is one flight which goes to Senegal, a country which uses CFA Franc currency.

The flag is: `TO8020`
