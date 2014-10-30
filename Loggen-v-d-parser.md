[11/19/12 2:51:38 PM] Hedde van der Heide: Als je problemen hebt met de parser via de admin utility kun je het beste een commandline test doen of als je een lokale setup hebt vanuit pycharm

De admin utility vuurt een ajax request af die op zijn beurt een django command aanroept, die ajax functie heeft een try except wrapper die enkel status 500 terug kan geven dus dat is een inhoudsloze fout melding

Je kunt dan het beste het XML bestand handmatig proberen te parsen, bijv

./manage.py import_iati_xml C:\desktop\test.xml

Voor je dit aanroept, ik heb in de parser een debugger zitten (dit zou moeten worden vervangen door een logger als siem dat wil verbeteren)

Als je PARSER_DEBUG op true zet (je kunt ook een range of single record markeren) krijg je van elke parse actie een print statement op de command line zo kun je zien waar hij nat gaat

[11/19/12 2:54:08 PM] Hedde van der Heide: Het kan natuurlijk ook al voor het parsen kapot gaan, door bijvoorbeeld een memory error, maar daar kan je dan apache logs voor tailen

[11/19/12 2:54:33 PM] Hedde van der Heide: Of een foutieve xml url bijvoorbeeld die status 400 gaf omdat er een redirect achter hing 