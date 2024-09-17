# Windows-komentotulkki

Windows-järjestelmässä voidaan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla. Komennot muistuttavat pitkälti vanhoja **DOS**käyttöjärjestelmän (Disk Operating System) komentoja. Tästä syystä puhutaan usein DOS-komennoista.

# Powershell-tulkki

Nykyisin Windows-käyttöjärjestelmän mukana tulee oma ohjelmointikieli, jonka tarkoitus on korvata vanhempi komenttitulkki, josta puuttuvat kunnolliset ohjelmarakenteet, kuten silmukat. Powershell on tarkoitettu komentojen suorittamisen automatisointiin ja siinä voi halutessaan käyttää varsinaisten Powershell-komentojen sijaan tutumpia DOS- tai Linux-komentoja.

| CMD/DOS | PowerShell | Linux | Tarkoitus |
|---|---|---|---|
md | mkdir | mkdir | Luo uuden hakemiston esim. `md libraries`
cd | Set-Location | cd | Vaihtaa hakemistoa, esim. `cd C:\Users\Adm` `.` on nykyinen hakemisto, `..` ylemmän tason hakemisto.
rd | Remove-Item | rmdir | Poistaa hakemiston, esim. `rd huuhaa`
dir | Get-ChildItem | ls | Näyttää hakemiston sisällön, esim. `dir C:\Users\Adm\Pictures`
type | Get-Content | cat | Tulostaa tekstitiedostojen sisällön, esim. `type requirements.txt`
copy | Copy-Item | cp | Kopioi tiedoston toiseen hakemistoon, esim. `Copy requirements.txt C:\Varmistukset\requirements.old`
del | Remove-Item |rm | Poistaa tiedoston, esim. `del requirements.txt`

> :warning: Samasta PowerShell komentosovelmasta (Commandlet) saattaa olla useita aliaksia. Esimerkiksi Remove-Item poistaa sekä hakemistoja, että tiedostoja. Siksi siihen on tehty aliakset sekä tiedoston, että  hakemiston poistamista varten. Alkuperäisessä DOS-käyttöjärjestelmässä tarvittiin erilliset komennot tiedoston ja kansion poistamiseen.

> :bulb: PowerShell mahdollistaa myös CMD-komentojen ja ohjelmien suorittamisen `&`-merkin avulla, esim, `&Excel` tai `&Excel.exe` käynnistää Excel-sovelluksen.

## Ohjausmerkit
Komentotulkissa, PowerShell-skripteissä ja Linux-terminaalissa käytetään ohjausmerkkejä. Ne ilmenevät seuraavasta taulukosta

| Symboli | Suomi | Englanti | Käyttötarkoitus |
|---|---|---|---|
&#124; | putki(tus) | pipe(line) | komennon tulosten ohjaaminen seuraavalle komennolle
`>` | uudelleen ohjaus | redirect | komennon tulosten ohjaaminen tiedostoon
`<` | tiedoston luku | read | komennon syötteen lukeminen tiedostosta (ei toimi kaikkien komentojen yhteydessä)
`.` | nykyinen hakemisto | current directory | viitataan siihen hakemistoon, jossa ollaan. Tarvitaan esim. `ps1`-tiedostojen ajamiseen, esim. `.\Activate.ps1`
`..` | isäntähakemisto | parent directory | käytetään siirryttäessä ylemmän tason hakemistoon `cd ..`
`~` | kotihakemisto | home directory | Windows: käyttäjän profiilipolku, Linux käyttäjän Home-kansio
`$` | dollari  dollar | muuttujan tunniste, esim. `$FileName`
`&` | et-merkki | and sign | ulkoisten ohjelmien suoritus, esim. `& Notepad.exe`
`/` | kauttaviiva | slash | Hakemistoerotin Linux ja html-ohjelmointi, DOS-komentojen valitsimet
`\` | kenoviiva | backslash | Hakemistoerotin Windows

> :reminder_ribbon: Graafisessa käyttöliittymässä hakemistoja (directory) kutsutaan kansioiksi (folder). Ohjelmien dokumentaatiossa pitäisi käyttää kansio-termiä vain käyttöliittymästä puhuttaessa ja hakemisto-termiä muualla.


Tarkempia ohjeita PowerShell-skriptien kirjoittamisesta löytyy
https://github.com/MikaVainio/Powershell/wiki
