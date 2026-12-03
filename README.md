# Projekt 1: Textový analyzátor / Project 1: Text Analyzer

**[Česky](#česky) | [English](#english)**

---

# Česky

Tento projekt je jednoduchý textový analyzátor napsaný v Pythonu. Program si nejprve vyžádá přihlašovací údaje uživatele a po úspěšném ověření mu umožní analyzovat jeden ze tří předpřipravených textů.

## Funkce programu
* **Ověření uživatele:** Přístup je povolen pouze registrovaným uživatelům po zadání správného jména a hesla.
* **Analýza textu:** Program u vybraného textu spočítá a vypíše:
  * Celkový počet slov.
  * Počet slov začínajících velkým písmenem (Titlecase).
  * Počet slov psaných pouze velkými písmeny (Uppercase).
  * Počet slov psaných pouze malými písmeny (Lowercase).
  * Počet čísel (numerických řetězců) a jejich celkový součet.
* **Sloupcový graf:** Program v terminálu vygeneruje jednoduchý textový graf pomocí hvězdiček, který vizuálně reprezentuje četnost jednotlivých délek slov v textu.

## Jak program spustit
Skript stačí spustit z terminálu. Nejsou vyžadovány žádné externí knihovny, program využívá pouze standardní funkce Pythonu.

```bash
python3 main.py
```

## Registrovaní uživatelé
Pro testování programu jsou k dispozici následující přístupové údaje (uživatel: heslo):
* `bob`: `123`
* `ann`: `pass123`
* `mike`: `password123`
* `liz`: `pass123`

---

# English

This project is a simple text analyzer written in Python. The program first asks for the user's credentials and, after successful verification, lets them analyze one of three prepared texts.

## Features
* **User authentication:** access is granted only to registered users after entering a correct username and password.
* **Text analysis:** for the selected text the program counts and prints:
  * the total number of words,
  * the number of titlecase words,
  * the number of uppercase words,
  * the number of lowercase words,
  * the number of numeric strings and their sum.
* **Bar chart:** the program draws a simple text chart of asterisks in the terminal showing how often each word length occurs.

## How to run
Just run the script from the terminal. No external libraries are needed; the program uses only the Python standard library.

```bash
python3 main.py
```

## Registered users
These credentials are available for testing (user: password):
* `bob`: `123`
* `ann`: `pass123`
* `mike`: `password123`
* `liz`: `pass123`
