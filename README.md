# Portfolio

- Udvikling og automatiseringsprojekter
- Python / API / SQL / COBOL - Mainframe / Power BI / Excel 

### COBOL / Mainframe

Opgavesæt udarbejdet af Danske Bank: 
- Generer et kontoudskrift:
    - Inputfiler banker.txt og transaktioner.txt
    - beregn total-saldo og valutakonvertering (DKK) 
	- Match filer på reg.nr og 
	- gruppere på kto.nr 
    - Statistik og analyser
- Fraud detection og AML-håndtering: 
    - Inputfiler KundeOplysninger.txt og SanctionList.txt.
    - Match kunder med sanktionspersoner på navn, aliaser, fødselsdato og land.
    - Beregn match-procent med Levenshtein Distance og generer en rapport

REPO: https://github.com/hbanhx/kontoudskrift_cobol

REPO: https://github.com/hbanhx/aml_cobol

### IGANGVÆRENDE: ETL DMI vejrdata (Python, PostgreSQL, Docker)
Dette er en extract, transform og load pipeline, som henter data fra DMI Open Data API (Frie Data), transformerer og loader vejrdata til SQL database. 

TODO:

- Tilføj periodisk extract med start/lookback, og implementer Tenacity timeout og retry i Extract modul 
- Tilføl data-staging layer, hvor rådata kvalitetskontrolleres (clean data)
- Ændre load modul til bulk indlæsning af kvalitetskontrolleret data til database

Danmarks Meteorologiske Institut: https://www.dmi.dk/frie-data

Repo: https://github.com/hbanhx/etl_dmi

### IGANGVÆRENDE: myDmi Open Data API (Python, FastAPI, PostgreSQL)
myDmi er et API projekt, der udstiller det data, som bliver hentet fra DMI Open Data API i etl_dmi app. 

myDmi API er udviklet i forlængelse af projektet: etl_dmi. 
DMI Open Data API -> etl_dmi: database -> myDmi API

Repo: https://github.com/hbanhx/my_dmi


### IGANGVÆRENDE: Sales Orders Integration (Python, FastAPI, SQL)
Automatiseringsproces der henter ordredata fra en mock Amazon database, transformerer rå data, beregner enhedspriser og moms, validerer data og genererer NAV/BC salgsordrer indlæser ordrerne til:

        - SQL database, 
        
        - mock NAV/Business Central API og 
        
        - til excel

        

Repo: https://github.com/hbanhx/etl_amazon_orders


### IGANGVÆRENDE: Payments Integration (Python, SQL)
Løsning at automatisere manuel bogføringsprocess af Amazon‑betalinger. Der genereres bogføringsjournal udligning af betaling og faktura.
Der bogføres gebyr, moms og nettoindbetaling.  

Repo: https://github.com/hbanhx/etl_amazon_transactions


### IGANGVÆRENDE: Intercompany Transactions & VAT Reconciliation (Python, SQL)
Automatisk synkronisering af fakturaer og kreditnotaer mellem to NAV/Business Central‑selskaber.  
Indeholder momsindberetning og afstemning.  

Repo: https://github.com/hbanhx/etl_intercompany_transactions

### IGANGVÆRENDE: API-integration (to-do)
Arbejder med mock‑API’er i FastAPI (fx Amazon, Business Central og SAP), der udveksler data mellem systemerne, og er tænkt som grundlag for ETL‑projekter i Python og SQL.

        - mock_amazon_api

        - mock_bc_api
        
        - mock_sap_api

Repo: https://github.com/hbanhx/FastAPI
