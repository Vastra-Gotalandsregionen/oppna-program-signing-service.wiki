

#L?sningsbeskrivning
<img src#"https://github.com/Vastra-Gotalandsregionen/oppna-program-signing-service/wiki/images/solution.png" width"800"/>

 1.  Klienten beg?r att f? n?got signerat(TBS ? To Be Signed) av SS. Rekommenderat ?r att skicka en kontrollsumma av TBS. Kontrollsumman ?r f?rslagsvis ber?knad utifr?n [SHA-2](http://en.wikipedia.org/wiki/SHA-2 )(t.ex. SHA-256) f?r att f? en ?kad s?kerhet. SS beh?ver ?ven ha en submitUri dit signaturen skall skickas n?r den ?r klar. Valbart(optional) ?r att skicka in en clientType.
 1.  Har ingen clientType skickats med visas ett val av tillg?ngliga clientTypes f?r anv?ndaren. SS tar fram ett block av html/xhtml([PKI](http://en.wikipedia.org/wiki/Public_key_infrastructure ) Client Code) baserat p? clientType och TBS som den visar f?r klienten.
 1.  [PKI](http://en.wikipedia.org/wiki/Public_key_infrastructure )-klienten startar upp f?r signering hos anv?ndaren.
 1.  Anv?ndaren matar in l?senord f?r sin privata nyckel och TBS signeras. [PKI](http://en.wikipedia.org/wiki/Public_key_infrastructure )-klienten postar signaturen [PKSC#7](http://en.wikipedia.org/wiki/Cryptographic_Message_Syntax ) eller [XML-Signature](http://www.w3.org/TR/xmldsig-core/ )) till SS. Vilket format som skickas till SS beror p? clientType.
 1.  Signaturen verifieras via en [OSIF](http://sveid.episerverhotell.net/SVEIDtemplates/SVEIDpage.aspx?id=124 ) tj?nst.
 1.  Status f?r hur valideringen gick skickas tillbaka till SS.
 1.  SS skickar signaturen till submitUri f?r lagring, detta sker ?ver ftps eller https. Om https v?ljs finns ?ven en m?jlighet f?r applikationen att sj?lv presentera status f?r signeringen (se steg 7). I annat fall kommer SS att hantera presentationen av status.
 1.  Om X sj?lv kan och vill presentera status f?r signeringen g?r den en [302 redirect](http://en.wikipedia.org/wiki/HTTP_302 ) till en url som hanterar presentationen. Om X vill ?verl?ta detta till SS r?cker det med att svara med en vanlig [200 OK](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes ) response.
 1.  Om SS f?r en [302 redirect](http://en.wikipedia.org/wiki/HTTP_302 ) fr?n X skickar ?ven SS en [302 redirect](http://en.wikipedia.org/wiki/HTTP_302 ) tillbaka till klienten med samma location som X satte i sin redirect. Om SS f?r en [200 OK](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes ) visar den en status sida f?r klienten.
 1.  [302 redirect](http://en.wikipedia.org/wiki/HTTP_302 ) till location satt av X.
 1.  X visar ett svar f?r klienten.
*Kommentarer*
 * Steg 10 och 11 kommer endast att intr?ffa om X g?r en [302 redirect](http://en.wikipedia.org/wiki/HTTP_302 ) i steg 8.

#S?kerhet
F?r att garantera s?kerheten b?r all kommunikation ske ?ver en krypterad anslutning ? https. Det finns dock fortfarande en risk att SS blir utsatt f?r en attack och [ers?tts av en "elak"](http://en.wikipedia.org/wiki/Man-in-the-middle_attack ) SS som byter ut signatur och certifikat. F?r att f?rhindra detta ?r det starkt rekommenderat att X s?tter upp [TLS](http://en.wikipedia.org/wiki/Transport_Layer_Security ) mot SS. [TLS](http://en.wikipedia.org/wiki/Transport_Layer_Security ) syftar till att genom utbyte av certifikat mellan SS och X kan X grantera att identiteten p? SS. Allts?, med tillg?ng till SS publika nyckel kan X verifiera att det ?r SS som skickar signaturen till submitUri.

#Ordlista
|| *Begrepp* || *F?rklaring* ||
|| TBS || To Be Signed. Data som skall signeras. ||
|| submitUri  || Uri dit signaturen skall skickas efter signering. ||
|| clientType || Typ av signering, i dagsl?get har Signeringstj?nsten st?d f?r !BankId, Nordea, Posten och SITHS. ||