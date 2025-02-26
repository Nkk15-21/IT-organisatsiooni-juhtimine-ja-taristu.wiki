# Privaatsuspoliitika Generaator

See tööriist võimaldab luua privaatsuspoliitika failid JSON ja HTML vormingus.

## Kuidas kasutada?

1. Käivita skript `privacy_policy.py`.
2. Sisesta ettevõtte nimi, email, andmed, andmete kasutamise viis ja salvestamise viis.
3. Skript kontrollib, kas email sisaldab sümbolit "@".
4. Sisesta oma nõusolek küpsiste kasutamiseks (jah/ei).
5. Skript loob failid `privacy_temp.json` ja `privacy_temp.html`.

## Näide koodist

```python
import json

cmpName = input("Sisestage oma ettevõtte nimi: ")
contEmail = input("Sisestage oma email address: ")


while "@" not in contEmail:
    print("Vigane email! Palun sisestage õige email.")
    contEmail = input("Sisestage oma email address uuesti: ")

contAndmed = input("Millised andmed salvestame? ")
dataUgs = input("Kuidas andmed kasutatakse? ")
dataStorage = input("Kuidas andmed salvestame? ")


cookie_agreement = input("Kas nõustute küpsiste kasutamisega? (jah/ei): ").lower()
while cookie_agreement not in ["jah", "ei"]:
    print("Palun sisestage kas 'jah' või 'ei'.")
    cookie_agreement = input("Kas nõustute küpsiste kasutamisega? (jah/ei): ").lower()

privacyData = {
    "cmp_Name": cmpName,
    'cont_Email': contEmail,
    'cont_Andmed': contAndmed,
    "data_Ugs": dataUgs,
    "data_Storage": dataStorage,
    "cookie_Agreement": cookie_agreement
}


with open("privacy_temp.json", "w", encoding="utf-8") as file:
    json.dump(privacyData, file, indent=4)
print("JSON fail on edukalt loodud!")


html_template = """
<!DOCTYPE html>
<html>
<head>
    <title>Privaatsuspoliitika</title>
</head>
<body>
    <h1>Poliitika pühendanud ettevõttele: - {cmp_Name}</h1>
    <p>Kontakt: {cont_Email}</p>
    <h2>Andmed:</h2>
    <p>{cont_Andmed}</p>
    <h3>Kuidas andmed kasutatakse?</h3>
    <p>{data_Ugs}</p>
    <h4>Kuidas andmed salvestame?</h4>
    <p>{data_Storage}</p>
    <h5>Küpsiste kasutamine:</h5>
    <p>Kasutaja nõusolek küpsiste kasutamiseks: {cookie_Agreement}</p>
</body>
</html>
"""

privacy_policy = html_template.format(**privacyData)
with open("privacy_temp.html", "w", encoding="utf-8") as file:
    file.write(privacy_policy)
print("HTML fail on edukalt loodud!")