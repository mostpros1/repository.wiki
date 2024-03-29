**Mostpros sprint 3**
* [Sprint 1](https://github.com/mostpros1/repository/wiki/Sprint-1-(Web))
* [Sprint 2](https://github.com/mostpros1/repository/wiki/Sprint-2-(App))

**Sprint doel:**
* Iteraties sprint 1 & 2. (Bekir, Jasmeet (web) & Dani (app))
* Database & data pipeline. Dynamodb, Lambda, S3, Cloudfront (Timon, Bekir, Dani, Matthew, Tim S.)
* User management Cognito (Timon, Bekir)
* Search web/app (Jasmeet, Dani)
* Chat web/app en data pipeline. Notificaties, mail, favorieten (Timon, Bekir, Dani, Matthew)
* Payments web/app en data pipeline (Timon, Bekir, Dani, Matthew)
* Booking & availability web/app en data pipeline (Bekir)
* Testing (Tarik (app) & (Abdel (web)
* [Revenue tool professionals](https://github.com/mostpros1/repository/issues/290) (Bekir, Dani)
* CI/CD pipeline web/app, [AWS business logic](https://github.com/mostpros1/repository/wiki/AWS-Business-Logic), [financial mgmt](https://aws.amazon.com/aws-cost-management/), [dev tools](https://aws.amazon.com/products/developer-tools/), verbeter Github wiki (onboarding/offboarding devs) (Bekir, Timon, Tim S.)
* Release on iOS TestFlight + Play Store interne test live (Matthew, Tim S., Bekir)

**Extra**
* AI home service chatbot ("Qi", "potential name")
* Scrapers
* Disaster recovery test
* HIL: Home Innovation Labs. Sustainable Value Creation.

**Sprint doel UX/UI:**
**Flowchart/Journeys offertestraat huiseigenaar + dashboard, onboardingflow vakspecialist + dashboard, search.**
**Flowchart/Journeys chat. Include mail, notifications & favorites**
**Appcenter (Overview page for apps within the app for home services, transport, daily services, ...)**
**Scan - Pay (request, group cost, cashback) - Jobs - Wallet (Coupons, Cards, Bookings, Tickets)**
**Legal center/happiness guarantee. **
**Final screens in figma at the top. Other screens at the bottom.**

**Sprint duur:**
* 11 maart 2024 tot 25 maart 2024 ( 2 weken )

**Sprint planning meeting:**
* 25 maart 2024
* Sprint doel voorleggen
* Samen bepalen welke backlog items meegenomen worden (issues)
* Taakverdeling obv issues
* Definition of done vaststellen (per issue?)

**Sprint review:**
* 25 maart 2024
* Duur van de review = 1 tot 2 uur
* Alle stakeholders aanwezig
* Het sprintdoel is niet gehaald. De problemen die in deze sprint verholpen hadden moeten worden zijn alleen maar groter geworden. Ontwikkeling van nieuwe functies verliep niet zoals gehoopt, veelal door problemen met AWS (Lambda en Amplify). Toch zijn er zeker wel nieuwe ontwikkelingen geweest, waaronder: Het dashboard voor zowel huiseigenaren als vakspecialisten is aanzienlijk uitgebreid, er zijn verbeteringen gemaakt aan de offertestraat (je wordt nu doorgelinkt naar de overzichtspagina en alle vakspecialisten kunnen gekozen worden) en de app heeft een nieuwe update gekregen (alle pagina’s uit het design zijn gemaakt, zoals de nieuwe scanfunctie). Ook achter de schermen is veel gebeurd, want de CI/CD-pipeline is verberterd. Er bestaat nu een template voor pull requests. Ook heeft User Management nieuwe ontwikkelingen doorgemaakt. Het registreren van gebruikers verloopt nu vlekkelozer. Plus de offertestraat is nu verbonden met de database. Helaas kan er nog geen gebruik gemaakt worden van SES en Lambda. Hierover is vaak contact opgenomen met Amazon en de benodigde stappen zijn meerdere keren uitgevoerd, maar het probleem, dat blijft.
* Hoewel de doelen niet zijn behaald, werkt het team wel steeds beter samen. Ook hier valt nog het één en ander te verbeteren, maar het gaat de goede kant op. Mogelijk meer contact met Domits zou zowel het team, als het individu verder kunnen helpen.

**Agenda sprint review:**
* Introductie met sprintdoel
* Presentatie voltooide items en demonstratie nieuwe functie
* Bespreking items die niet voltooid zijn en waarom
* Feedback en reflectie
* Aanpassingen bespreken voor volgende sprint (retrospective)

**Sprint retrospective**
* Dit zijn de verbeteringen voor volgende sprint bespreken
* De aankomende sprint staat de focus vooral op alle grote problemen oplossen, die al opgelost hadden moeten worden in de vorige sprint (AWS), het uitbreiden en documenteren van de database en de integratie van chat/payments.
* Om deze problemen met AWS op te kunnen lossen dient er weer contact te worden gezocht met AWS.
* Problemen gerelateerd aan de CI/CD-pipeline zijn vooral individuele problemen en dienen ook individueel te worden opgelost.

**Verdeling**
* Bekir: Lead web/app dev, database, booking & availability
* Stijn: Design customer journeys 
* Timon: Database, backend
* Dani: App development
* Jasmeet: Front-end, onboarding & dashboards
* Abdel: web test development
* Tarik: app test development
* Matthew: Sprint 1t/m5, app development
* Max/Robin/Timo/Jelani: General dev support

**Mostpros**
* Web
* 20% of time on improvements basics
* App
* 80% of time on improvement basics and optimizations
* Onboarding home owner
* Onboarding home professional
* Home
* Search
* Scan - Pay (request, group cost, cashback) - Jobs - Wallet (Coupons, Cards, Jobs)
* Appcenter (Overview page for apps within the app for transport, daily services, ...)
* Notifications
* Dynamic listings of pros
* Messages
* Search
* Notifications
* Jobs (redirect to tab in wallet)
* Favorites
* Messages
* AI Chatbot - Names:"Qi", "..."
* Round plus icon upper right for extra settings (new contact, new group, new community, new distribution list
* Account
* Settings
* My Account
* Jobs (redirect to tab in wallet)
* Messages
* Transactions
* Reviews
* Wallet
* Help Center