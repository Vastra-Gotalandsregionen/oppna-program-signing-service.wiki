



# Introduktion 

Signeringstj?nsten ?r framtagen f?r att andra system skall f? hj?lp med att signera viktig information och dokument. Detta g?rs i dagsl?get genom att posta in signeringsdata till tj?nsten. Nedan f?ljer en kortfattad tutorial ?ver hur man som konsument anv?nder sig av signeringstj?nsten.

# Krav 

F?r att kunna f?lja denna tutorial s? kr?vs f?ljande
 1.  En fungerande instans av signeringstj?nsten.
 1.  [://install.bankid.com BISP](https) ?r installerat p? klienten.
 1.  Tillg?ng till antingen ett h?rt eller mjukt !BankId-certifikat.

# Klara, F?rdiga, G?! 
 * Anta att vi vill signera f?ljande text: _S?tt in 1000 kronor p? konto 123456-7_.
 * Anta ?ven att vi vill g?ra det med ett !BankId-certifikat.
 * Dessutom antar vi att signeringstj?nsten finns p? f?ljande adress: https://signer-service.com.

Skapa d? en html-sida med f?ljande formul?r:

    <form method#"post" action"https://signer-service.com/sign/prepare">
      <input name#"tbs"  value"S?tt in 1000 kronor p? konto 123456-7" type="text" />
      <input name#"submitUri"  value"http://myapplication.com/saveSignature" type="text" />
      <input name#"clientType" value"BankId" type="text" />
      <input type#"submit" value"Signera" />
    </form>
     

|| *Parameter* || *F?rklaring* ||
||tbs||Inneh?ller den data som man vill signera. I ett mer realistiskt exempel s? b?r ett kondensat(hash) r?knas fram f?r signering ist?llet.||
||submitUri||Uri dit man vill skicka signaturen. Kan vara antingen en servlet eller en ftp-server. I praktiken b?r denna ?verf?ring g?ras ?ver ssl.||
||clientType||Det certifikat som man vill signera med (!BankId, Telia, Nordea eller SITHS)||


N?r formul?ret postats in kommer signeringstj?nsten att visa f?ljande f?nster f?r anv?ndaren d?r l?senordet f?r !BankId-certifikatet matas in:

<img src#"https://github.com/Vastra-Gotalandsregionen/oppna-program-signing-service/wiki/images/BankId-Sign.png" width"400"/>

Signaturen skickas till den angivna adressen i _submitUri_. Mottagaren av signaturen ?r antingen en servlet eller en ftp-server. I fallet d?r man har en servlet som mottagare s? visas h?r ett exempel p? hur en s?dan skulle kunna implementeras i springs mvc-ramverk:


    @RequestMapping(value # "/saveSignature", method  RequestMethod.POST)
      public void postback(@RequestBody byte[] signature) {
      signatures.store(signature);
    }
    

# Klart!  
F?r att f? en mer djupg?ende genomg?ng kika p? InDepth.