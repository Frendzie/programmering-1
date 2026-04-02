# programmering-1


"""behöver göra en kod som låter användaren slå in priset per instruktion, vilket blir första raden av koden.
andra raden av koden bestämmer att moms = 0.25 """

price = input("Ange pris på produkten: ")
MOMS = 0.25

"""För räkna ut slutgiltiga priset skapar jag en variabel med namnet "final_price", här kombinerar jag price som är varierande
beroende på input av användaren som jag senare gångar med moms (0.25) för att avgöra vad momsen blir på x "input"
efter det adderar jag ihop den uträknade momsen med det input (price) som användaren skrivit in"""
#behöver lägga till float innan price annars blir det syntax error vid uträkning då python ser det som en str istället för float
final_price = MOMS * float(price) + float(price)

"""För göra det mer användar-vänligt lägger jag till en mening med hjälp av en f-string innan priset visas, samt
:2f. för endast visa 2 decimaler efter priset. Då blir slutresultatet: 
"Priset på din vara är "X.XX""(beroende på vad priset nu blir)"""

print(f"Priset på din produkt inklusive moms är {final_price:.2f}")



#För göra koden mer användarvänlig skapar jag print funktion som berättar syftet med kommande kod.
print("Hej, nu ska vi räkna ut medelvärdet av dina poäng från proven!")

"""Behöver nu skapa 3 olika variabler för att användaren ska kunna mata in 3 olika inputs eftersom den gjort 3 prov
och vill räkna ut medelvärdet av dessa, sätter float innan input för konvertera input från string til float.
(Lägger till en while loop, utvecklar detta vid senare kommentar)"""

while True:
    try:
        prov1 = float(input("Ange dina poäng från prov 1: "))
        prov2 = float(input("Ange dina poäng från prov 2: "))
        prov3 = float(input("Ange dina poäng från prov 3: "))

        #Sedan behöver jag skapa en variabel som representerar medelvärdet vilket blir "medelvärde" variabeln.
        medelvärde = (prov1 + prov2 + prov3) / 3

        #Denna rad visar ifall om medelvärdet överskrider 90 så skriver programmet ut "Bra jobbat!"
        if medelvärde > 90:
            print(f"Ditt medelvärde blev {medelvärde:.2f}, Bra jobbat!")

        #Om istället medelvärdet blir 90 eller mindre skapar vi en kod för att förbättra användarvänligheten (med 2 decimaler)

        else:
            if medelvärde <= 90:
                print(f"Ditt medelvärde blev {medelvärde:.2f}!")
        break
    except ValueError:
        print("Ogiltig inmatning, försök igen")

    """För utveckla på while-loop som jag tog upp som förbättringsområde vid tidigare inlämningsuppgift tänkte jag det
    var ett bra tillfälle implementera det, while loopen gör att koden körs endast en gång ifall användaren använder
    sig av giltiga inmatningar (p.g.a break funktionen), vilket i detta tillfälle är nummer som inte är en sträng. 
    Skulle användaren istället skriva in exempelvis "Hej" istället för nummer skulle då koden printa "Ogiltig inmatning, försök igen" 
    och därefter skulle koden börja om tills rätt inmatning anges av användaren"""

#Skriver ut till användaren funktionen och syftet med programmet
print("Nu ska vi räkna ut antalet vokaler i din text! ")

#Loopar tills användaren matar in ett giltigt heltal.
while True:
    try:
        #Sparar värdet av hur många texter användaren vill räkna ut vokaler på
        antalet_texter = int(input("Ange hur många texter du vill räkna ut antalet vokaler på: "))
        break
    #Hanterar felaktig inmatning så programmet inte kraschar och låter användaren försöka igen.
    except ValueError:
        print("Ogiltig inmatning, försök igen!")

#Skapar lista för att lagra användarens texter
text_lista = []

#Gör en for-loop för "X" antal texter från användaren
for i in range(antalet_texter):
    #äser in en text från användaren
    text = (input(f"Ange texten {i+1}: "))
    #Lägger till texten i listan
    text_lista.append(text)


#Definierar vilka bokstäver som räknas som vokaler.
vokaler = "aeiouyåäö"
#En "räknare" för antalet vokaler i texten.
antalet_vokaler = 0

#for-loop för att ta reda på hur många vokaler det är i texten/texterna som sparats i listan.
for text in text_lista:
    for letter in text.lower():
        if letter in vokaler:
            #för varje vokal i listan läggs +1 till i räknaren.
            antalet_vokaler += 1

#Skriver ut resultatet beroende på om den en eller flera texter.
if antalet_texter == 1:
    print(f"Det är totalt {antalet_vokaler} antal vokaler i texten")
elif antalet_texter > 1:
    print(f"Det är totalt {antalet_vokaler} antal vokaler i texterna")


"""Ett program som beräknar kapital-utvecklingen per år, över en 5 års period, med startkapital på 100 000 Kr.
Samt den totala ökningen av kapitalet efter denna period"""

#Skriver ut till användaren funktionen och syftet med programmet
print("Räkna ut din kapitalutveckling på startkapital av 100 000kr under en 5 års period!")
#Förklarar HUR användaren ska ange räntesatsen
print("Exempel: Om din räntesats = 5% ange då 5.")

#kapital_utveckling lista för att lagra kapitalets utveckling per år.
kapital_utveckling = []

# Definierar startkapitalet.
startkapital = 100000

# Läser in användarens räntesats och omvandlar till tillväxtfaktorn och skapar en lista.
while True:
    try:
        räntesats = float(input("Ange din räntesats: "))
        # Säkerställer inget negativt nummer anges.
        if räntesats >= 0:
            räntesats_konverterad = (räntesats / 100) + 1
            break
        else:
            print("Ogiltig inmatning ange ett positivt nummer")

    # Hanterar felaktig inmatning så programmet inte kraschar och låter användaren försöka igen.
    except ValueError:
        print("Ogiltig inmatning, ange ett giltig nummer")

# Loopar över 5 år för att beräkna kapitalutvecklingen med ränta.
for i in range(1,6):
        # Här beräknas kapitalet efter i år med ränta-på-ränta
        kapital_utveckling_övertid = (räntesats_konverterad**i) * startkapital
        # Sparar kapitalet för kunna presentera utvecklingen senare.
        kapital_utveckling.append(kapital_utveckling_övertid)

# Skapar denna print funktion för användarvänligheten, gör tabellen mer stilren.
print(f"{'År':<5}{'Kapital (Kr)':>15}")

# Använder mig av enumerate för att skriva ut år och belopp tydligt (1-5 år), med start år 1.
for år, belopp in enumerate(kapital_utveckling, start=1):
    print(f"{år:<5}: {belopp:>10.2f} Kr")
# Skriver ut den totala vinsten av X räntesats efter 5 år.
print(f"\nDin totala ökning av kapitalet med {räntesats}% ränta = {kapital_utveckling[-1]-startkapital:.2f} Kr")


#Presenterar för användaren syftet med programmet
print("Nu ska vi ta reda på hur den binära formen av dina nummer ser ut!")

#Låter användaren välja hur många nummer personen ska konvertera till binär form
antal_nummer = int(input("Ange hur många olika nummer du vill konvertera till binär form: "))

#Skapar 2 listor för respektive nummerform
heltal_lista = []
binär_lista = []

#En while-loop för som loopar igenom antalet gånger användaren valt, och lägger till användarens värden i listorna.
for i in range (antal_nummer):
    while True:
        try:
            heltal = int(input (f"{i+1}. Ange ett heltal: "))
            heltal_lista.append(heltal)
            binär_lista.append(bin(heltal))
            break
    #Hanterar ogiltig inmatning.
        except ValueError:
            print("Ogiltig inmatning, ange ett nummer!")

#Loopar igenom båda listorna och skriver ut deras värden.
for heltal, binärt in zip(heltal_lista, binär_lista):
    # Skrivs i denna form för göra det tydligt för användaren
    print(f"Talet {heltal} blir {binärt} i binär form")


#Program som analyserar meningar: räknar ut ord och visar första och sista ordet.

# Skapar en lista för lagra varje mening som en lista av ord
text_lista = []

"""loop som frågor hur många meningar användaren vill analysera, anpassar därefter 
texten om input är singular eller plural"""
while True:
    try:
        # Låter användaren ange hur många meningar den vill analysera
        antal_texter = int(input("Ange hur många meningar du vill analysera: "))
        if antal_texter >= 2:
            print("\nNu ska vi ta reda på antalet ord i dina meningar, samt första och sista ordet av dem\n")
            break
        elif antal_texter == 1:
                print(f"\nNu ska vi ta reda på antalet ord i din mening, samt första och sista ordet av den\n")
                break
        else:
            print("Ange ett positivt tal")
    except ValueError:
        print("Ogiltig inmatning, ange heltal")

"""Läser in antalet meningar användaren angivit, säkerställer det är minst 2 ord 
Sparar varje mening som en lista av ord i text_lista"""
for i in range(antal_texter):
    while True:
        text = input(f"{i + 1} Skriv en mening med MINST 2 ord: ").strip()
        # Delar upp texten till en lista av ord för senare analys
        text = text.split()
        # Säkerställer meningar med minst 2 ord accepteras och läggs till i listan
        if len(text) >=2:
            text_lista.append(text)
            break
        # Om texten < 2 ord skrivs "Ogiltig inmatning" ut
        else:
            print("Ogiltig inmatning")

"""Användning av enumerate funktionen för att skriva ut indexen på texten + de olika värden av texterna i listan
indx = meningens nummer (index), mening = lista med ord i meningen"""
print("--------------------------------------------------")
# Använder mig av start=1 så indx ska börja från 1 istället för 0
for indx, mening in enumerate(text_lista, start=1):
    print()
    print(f"[Mening {indx}]")
    print(f"Antal ord i meningen är: {len(mening)}")
    # Mening[0] blir första ordet i listan, medan mening[-1] blir sista ordet
    print(f"Första ordet i din mening är: {mening[0]}")
    print(f"Sista ordet i din mening är: {mening[-1]}")
    print()
    print("--------------------------------------------------") #Endast för läs och användarvänligheten

    import random
resultat = []


while True:
    try:
        antal_kast = int(input("Ange hur många tärningskast du vill göra: "))
        if antal_kast > 0:
            for i in range(antal_kast):
                tärnings_kast = random.randint(1, 6)
                resultat.append(tärnings_kast)
                print(f"KAST{i + 1}: {tärnings_kast}")
            break
        else:
            print("Ange ett positivt nummer! ")
    except ValueError:
        print("Ogiltig inmatning, ange ett nummer! ")


print(f"Summan av dina kast bli {sum(resultat)}")










""" Använd import random och random.randint()
- Skapa en funktion för att kasta en tärning
- Skriv en funktion som returnerar summan av två kast
- Kommentera koden tydligt och följ kodstil"""


värden = []

while True:
    try:
        antal_gånger = int(input("Ange hur många gånger du vill köra programmet: "))
        if antal_gånger <= 0:
            print("Ogiltig inmatning ange ett positivt tal")
            continue
        else:
            break
    except ValueError:
        print("Ogiltig inmatning, försök igen")


for i in range(antal_gånger):
    while True:
        try:
            slut_primtal = int(input("Ange ett heltal: "))
            if slut_primtal > 0:
                värden.append(slut_primtal)
                break
            else:
                print("Ange positivt värde")
        except ValueError:
            print("Ogiltig inmatning, försök igen")

def is_prime(n):
    if n < 2:
        return False
    if n == 2:
        return True

    for i in range(2, n):
        if n % i == 0:
            return False

    return True


for index, nummer in enumerate(värden, start=1):
    print(f"Tal {index} | Primtal upp till {nummer}:")
    for tal in range(1, nummer +1):
        if is_prime(tal):
            print(tal, end=" ")
    print("\n")

















"""
 Använd input() för att ta in ett heltal
- Skapa en funktion is_prime(n) som avgör om n är ett primtal
- Använd en loop för att skriva ut alla primtal upp till det inmatade talet
- Kommentera kod, använd tydliga namn och struktur

- Programmet ska hantera felinmatning, till exempel sträng istället för tal
"""


def get_positive_int(message):
    while True:
        try:
            value = int(input(message))
            if value > 0:
                return value
            print("Enter a positive number")
        except ValueError:
            print("Invalid input")


def get_age(person):
    while True:
        try:
            age = int(input(f"Person {person} | Age (1-100): "))
            if 1 <= age <= 100:
                return age
            print("Invalid age")
        except ValueError:
            print("Invalid input")


def get_gender(person):
    while True:
        gender = input(f"Person {person} | Gender (M/F): ").lower()
        if gender in ["m", "male"]:
            return "male"
        elif gender in ["f", "female"]:
            return "female"
        print("Invalid gender")


def average(lista):
    return sum(lista) / len(lista) if lista else 0


# Huvudprogram
men_ages = []
female_ages = []

quantity = get_positive_int("How many people?: ")

for i in range(1, quantity + 1):
    age = get_age(i)
    gender = get_gender(i)

    if gender == "male":
        men_ages.append(age)
    else:
        female_ages.append(age)

print("\n--- RESULT ---")
print(f"Average male age: {average(men_ages):.2f}")
print(f"Average female age: {average(female_ages):.2f}")



def get_tal():
    numbers = []
    while True:
        try:
            n = int(input("Hur många tal vill du mata in?: "))
            if n > 0:
                break
            else:
                print("Ange ett positivt tal")
        except ValueError:
            print("Ogiltig inmatning")

    for i in range(n):
        while True:
            try:
                tal = int(input("ange ditt tal"))
                numbers.append(tal)
                break
            except ValueError:
                print("Ogiltig inmatning")
    return numbers


def is_even(n):
        if n % 2 == 0:
            return True
        else:
            return False

lista = get_tal()

for tal in lista:
    if is_even(tal):
        print(f"{tal} = Jämt")
    else:
        print(f"{tal} = Udda")










"""🟢 Övning 3: Jämnt eller udda

Uppgift:
Skriv:

def is_even(n):

👉 Returnera:

True om talet är jämnt
False annars"""

"""
🟢 Övning 3: Jämnt eller udda

Uppgift:
Skriv:

def is_even(n):

👉 Returnera:

True om talet är jämnt
False annars


🟢 Övning 4: Största talet

Uppgift:
Skriv:

def find_max(lista):

👉 Returnera största värdet i listan
(utan att använda max() om du vill träna extra)

🟢 Övning 5: Primtal (du kan redan denna 👀)

Uppgift:
Skriv:

def is_prime(n):

👉 Returnera True/False

Extra:

Skriv en funktion som skriver ut alla primtal upp till n
🟢 Övning 6: Räkna vokaler

Uppgift:

def count_vowels(text):

👉 Returnera antal vokaler (a, e, i, o, u, y)

🟢 Övning 7: Enkel meny (lite svårare ⭐)

Uppgift:
Skapa funktioner:

def show_menu():
def get_choice():

👉 Programmet ska:

Visa meny
Låta användaren välja
Köra olika funktioner
🟢 Övning 8: Miniräknare ⭐

Uppgift:
Skriv funktioner:

def add(a, b):
def subtract(a, b):
def multiply(a, b):

👉 Använd dem i ett program

🟢 Övning 9: Åldersanalys (lik din uppgift)

Uppgift:
Skriv funktioner:

def get_age():
def get_gender():
def calculate_average(lista):

👉 Bygg ett program som din tidigare uppgift

🟢 Övning 10: Lista → filtrera ⭐

Uppgift:

def get_even_numbers(lista):

👉 Returnera bara jämna tal

"""
